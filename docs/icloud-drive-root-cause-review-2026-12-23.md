<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# iCloud Drive 0 B 根因复核（2026-12-23）

本文先做静态复核，没有真机日志。结论是**高置信的代码级根因候选**，不是已证实的最终结论；补丁已提交为 `7408663c`，仍待真机日志确认。最后一节给出用一条日志确认/推翻它的方法。

## 零、结论

**根因候选：`ikernel` 把 `com.apple.decmpfs` 的 dataless 元数据当成了“文件有没有数据”的真相，而不是看实际数据。**

具体有三处：

1. `read_dataless_decmpfs_hdr()` 只要头有效，就无视 `st_size > 0`，让 `apply_dataless_stat()` 把 `st_size` 覆盖成头里的 `usz`、`st_blocks` 覆盖成 0（`kernel/darwin.cpp:339-381`）。
2. `F_MOVEDATAEXTENTS` 用这个被覆盖后的“逻辑大小”判断源/目标是否可搬，拒绝了两个合法状态（`kernel/bsd.cpp:1463-1477`）：
   - 目标是 dataless 占位符（`st_size=0`，头里 `usz=N`）→ `dst_logical != 0` → `EFBIG`；
   - 源是“克隆自占位符、已经写入 N 字节，但仍带着占位符头”的 wharf 文件 → `SF_DATALESS && src_logical > 0` → `EINVAL`。
3. `B_fsetxattr("com.apple.decmpfs")` 只写 xattr，不维护 `UF_COMPRESSED` 与 xattr 的配对（`kernel/bsd_fs.cpp:3897-3960`）；`clear_dataless_on_truncate()` 又只在 `UF_COMPRESSED` 置位时才删头（`kernel/darwin.cpp:387-400`），于是留下“0 B + 悬空 `usz=0` 头 + `fl=0x40`”的最终状态。

这条链能逐项对上上一手采到的现象，见第一节。**如果 `a770e01e` 的日志里出现 `fpd fcntl F_MOVEDATAEXTENTS ... sz>0 ... err=22`，这个根因就基本坐实。**

## 一、完整因果链（与已观测现象逐项对应）

| # | 步骤 | 代码依据 | 对应现象 |
| --- | --- | --- | --- |
| 1 | 可见文件是 dataless 占位符：`st_size=0`，`com.apple.decmpfs` 头 `usz=N`，`UF_COMPRESSED` 置位 | `0x80104a39` 的 `set_dataless_cmpfs_attrs()`（`kernel/bsd_fs.cpp:4230`） | Files 里能看到名字/大小 N，但本地没有数据块 |
| 2 | `fileproviderd` 让 wharf 暂存文件继承同一个 decmpfs 头（clone/copy 保留 metadata），再把下载字节写进去 | `clone_entry()` 复制 `UF_COMPRESSED` 与 `decmpfs`（`kernel/bsd_fs.cpp:718-733`）；写路径（`B_write`/`B_pwrite`/`B_writev`）没有任何清 dataless 的逻辑 | `cloudd -> bird -> fileproviderd` 写下了完整 21408 B / 14172 B |
| 3 | 写完之后 `st_size` 是 21408，但头还在；`apply_dataless_stat()` 仍把 `st_size` 报成 `usz`，`st_blocks` 报成 0 | `kernel/darwin.cpp:368-381` | 调用方看到的“逻辑大小”与实际字节不一致；若 `usz=0`，就是 0 B |
| 4 | `F_MOVEDATAEXTENTS(src=wharf, dst=可见文件)` 先检查目标：`dst_st.st_size == 0`，但 `dst_logical == N` → `EFBIG` | `kernel/bsd.cpp:1477` | 第一次搬移失败 |
| 5 | `fileproviderd` 为满足“目标必须为空”的语义，`ftruncate(dst, 0)` 并重写 `decmpfs` 头 `usz=0` | 观测到的 `ikernel: ftruncate clear_dl` + `fsetxattr(decmpfs, opts=0, len=36, usz=0)` | 目标变成 0 B；头里的 N 被改写成 0 |
| 6 | 重试时检查源：wharf 文件 `st_size=21408`，但仍有有效 dataless 头，`src_logical=N>0` → `EINVAL` | `kernel/bsd.cpp:1468-1470` | 搬移再次失败，数据留在 wharf，可见文件仍是 0 B |
| 7 | `bird` 放弃并重排下载 | 观测到的 `BRCloudDocsErrorDomain:115` → `CKErrorDomain:20` → `NSCocoaErrorDomain:3072` | 文件最终 0 B、悬空头、`metadata_size=0` |

这条链的关键点：**第 4 步的 `EFBIG` 和第 6 步的 `EINVAL` 都是因为读 metadata，而不是读 `st_size`。** 只要把“有没有数据”的判断改回物理大小，两个检查都会放行，数据就能落到可见文件。

## 二、时间线佐证

- 最后一次确认完整下载是 `99274182`。当时 `do_fcntl()` 里**根本没有 `case 69`**，`F_MOVEDATAEXTENTS` 落到 `default: EINVAL`（`git show a7745374^:kernel/bsd.cpp`）。
- 也就是说：**FPFS 在 `EINVAL` 时有可用的回退路径，下载能成功。**
- `a7745374` 新增了 `F_MOVEDATAEXTENTS` 实现。它现在会对“目标有逻辑大小”和“源有 dataless 头”返回错误，或者对“空源”返回成功——两种都可能让 FPFS 不再走原来那条能成功的回退。
- 0 B 在 `e38f5b31` 就已存在，早于 `a7745374`，所以还有第二条独立诱因（见第四节 purgeable 实验）；但当前 `a770e01e` 仍失败，`F_MOVEDATAEXTENTS` 的拦截足以单独解释。

## 三、最小补丁（已应用：`7408663c`，待真机验证）

### 3.1 让 dataless 头不再覆盖真实数据

```diff
--- a/kernel/darwin.cpp
+++ b/kernel/darwin.cpp
@@ static bool read_dataless_decmpfs_hdr(...)
   struct ::stat st{};
   int sr = fd >= 0 ? fstat(fd, &st) : (follow ? ::stat(host_path, &st) : lstat(host_path, &st));
   if (sr != 0) return false;
+  // A dataless header describes a file with no data. Once data exists (fileproviderd
+  // writes downloaded bytes into a cloned placeholder), the header is stale: report
+  // the physical size and do not synthesize SF_DATALESS, or stat/getattrlist say 0.
+  if (S_ISREG(st.st_mode) && st.st_size > 0) return false;
   // iOS fileproviderd also writes DATALESS_CMPFS_TYPE ...
```

### 3.2 允许把数据搬进 dataless 占位符

```diff
--- a/kernel/bsd.cpp
+++ b/kernel/bsd.cpp
@@ Sys do_fcntl_movedataextents(int src_fd, int dst_fd)
-  if (dst_st.st_size != 0 || dst_logical != 0) return fail(d::EFBIG_);
+  // F_MOVEDATAEXTENTS swaps data only (XNU fcntl.h): a dataless placeholder has
+  // zero data bytes even when its decmpfs header records a nonzero logical size.
+  if (dst_st.st_size != 0) return fail(d::EFBIG_);
```

`dst_logical` 仍会由 `apply_dataless_stat()` 填充（取地址即视为使用）；若担心 `-Wunused`，可直接传 `nullptr`。

### 3.3 为什么这两处就够了

- 第 3.1 处让 wharf 文件在写入后不再被当成 dataless，`F_MOVEDATAEXTENTS` 的源检查自然通过；`getattrlist`/`stat` 也会返回 21408 而不是 0。
- 第 3.2 处让占位符（`st_size=0`、`usz=N`）可以直接作为目标，`fileproviderd` 不需要先 `ftruncate(0)` 把头改成 `usz=0`，从而不会丢掉逻辑大小。
- 数据搬完后，`clear_dataless_on_truncate(dst)` 会在 `UF_COMPRESSED` 置位时清掉目标的头，最终是“有数据、无 dataless 头”的正常文件。

### 3.4 可选加固

`B_fsetxattr("com.apple.decmpfs")` 目前不维护 flag 与 xattr 的配对。可在写成功后：

- 若头是 dataless 且文件非空：要么拒绝（`EINVAL`），要么原子地 `truncate(0)` 并置 `UF_COMPRESSED`；
- 若只是更新占位符头：保持 `UF_COMPRESSED` 与头同时存在。

`clear_dataless_on_truncate()` 也应在 `UF_COMPRESSED` 未置位但 `com.apple.decmpfs` 存在时删除这个悬空头（当前直接 `return`）。

## 四、如果补丁后仍是 0 B：按顺序做三个 A/B

### 实验 A：恢复 `F_MOVEDATAEXTENTS` 的 `EINVAL`（隔离“新实现压掉回退”）

把 `case 69` 改回 `return Sys::fail(d::EINVAL_);`，保留其他所有修复。`99274182` 就是这个行为且下载成功。如果这样能下载，说明问题在“新实现返回了错误的成功/错误码”，而不是 FPFS 本身。

### 实验 B：停掉假的 purgeable fallback（隔离“下载完被当成可驱逐”）

两处 fallback：

- `do_getattrlist()` 的 `EF_IS_PURGEABLE` 补丁（`kernel/bsd_fs.cpp:1472-1484`）；
- `0x40084a47` 的 `mark = 0x0905` 补丁（`kernel/bsd_fs.cpp:4774-4792`）。

它们会给**任何** `st_size > 0`、没有 `user.idroid.purgeable` 的 `/private/var` 同步根文件发“可驱逐”。这正是 `8f56122a`..`5a0c8096` 在 12-20 17:00 之后加入的实验；`99274182` 时没有。先只保留“有 `user.idroid.purgeable` 才报 purgeable”，测一次下载。若 0 B 消失，根因就是“刚下载完就被 FPFS 当成可驱逐并 evict”。

### 实验 C：抓一条确认日志

不需要开 `--log trap`，现有的 `logf` 就够。看：

```text
ikernel: fpd fcntl F_MOVEDATAEXTENTS src_fd=... ino=... sz=... -> dst_fd=... ino=... dsz=... err=...
ikernel: fpd fcntl F_TRANSFEREXTENTS ...
ikernel: fpd fcntl F_MAKECOMPRESSED ...
ikernel: ftruncate clear_dl ...
ikernel: fpd decmpfs ... usz=...
```

判定：

- `MOVEDATAEXTENTS` 出现 `err=22`，且 `sz>0` → 本文根因成立；
- 只有 `MOVEDATAEXTENTS` 成功、但随后 `ftruncate clear_dl` 又出现 → 是后续 evict，转实验 B；
- 完全没有 `MOVEDATAEXTENTS` → FPFS 走了 `clonefile`/`copyfile`，检查 `clone_entry()` 是否把 dataless 头一起复制，再按 3.1 修；
- 出现 `F_MAKECOMPRESSED ... err=22` 且 `cur & UF_COMPRESSED` → 我们的实现拒绝“已压缩”文件，和 XNU 的 `F_MAKECOMPRESSED` 语义不一致，单独修。

## 五、不要追的方向（已排除）

- **`F_TRANSFEREXTENTS` 空操作不是 0 B 主因。** XNU `fcntl.h` 的定义是“Transfer allocated extents **beyond leof** to a different file”，搬的是 EOF 之外的预分配空间，不是可见文件内容。当前实现校验后返回 0 对内容物化没有影响。
- **`0xc0284a20` 对普通文件返回 `ENOTDIR` 不是回归。** `1e09ad89` 就刻意这样做，且 `99274182` 的完整下载包含它；`fileproviderd` 能处理这个错误。
- **persona / jetsam / `0x80084a02`** 已在 `a7745374` / `c83253e8` 处理过，且现象已经消失，不要回退。
- **`6a4a2f52` / `0b5d64d4` / `626ea4c9` / `7077b58c`** 不是 0 B 的引入点（上一手已二分排除）。

## 六、次要但应修的语义问题

1. `B_fsetxattr("com.apple.decmpfs")` 不维护 `UF_COMPRESSED` ↔ xattr 配对，能留下悬空头（`kernel/bsd_fs.cpp:3945-3960`）。
2. `clear_dataless_on_truncate()` 在 `UF_COMPRESSED` 未置位时不删悬空头（`kernel/darwin.cpp:395-400`）。
3. `set_dataless_cmpfs_attrs()` / `finalize_dataless_cmpfs_evict()` 会无条件 `truncate(0)`，没有校验头里的 `usz` 是否等于当前文件大小；调用方传 0 就会把非空文件变成 0 B（`kernel/bsd_fs.cpp:4300-4310`、`:4370-4390`）。至少应在 `st_size > 0 && usz == 0` 时拒绝或记录。
4. `F_MAKECOMPRESSED` 拒绝 `O_RDONLY` fd，但 XNU 的 `F_MAKECOMPRESSED`/`F_TRANSFEREXTENTS` 允许通过只读 fd 变更文件；若日志显示 `err=9/22`，按 XNU 放宽。

## 七、下一步

1. 第三节的两处补丁已在 `7408663c`；构建后抓第四节 C 的日志，确认 `stale dataless hdr` 与 `F_MOVEDATAEXTENTS` 的结果。
2. 若 0 B 消失，再单独跑实验 B，确认 purgeable 实验是否也应回退，避免“能下载但一小时后又被驱逐”。
3. 若补丁无效，按实验 A → B → C 的顺序隔离，不要同时改三处。
