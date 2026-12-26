<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# iCloud Drive 0 B 下载问题接手记录（2026-12-23）

本文接手 `feat/icloud-appstore-port` 在 2026-12-21 之后的进度，只记录**能在仓库里复核的事实**、上一手留下的判断，以及下一次实机取证的执行顺序。历史阶段见
[icloud-appstore-progress.md](icloud-appstore-progress.md)（12-20 快照）与
[icloud-appstore-pitfalls.md](icloud-appstore-pitfalls.md)。对 0 B 的更具体代码级根因复核见
[icloud-drive-root-cause-review-2026-12-23.md](icloud-drive-root-cause-review-2026-12-23.md)。

## 零、接手结论

1. 代码侧已经针对 iCloud Drive 的 syscall/fsctl 缺口做了两轮集中修复（`a7745374`、`c83253e8`）和一轮 store 侧放宽（`4cd8b16b`），并在 `7408663c` 提交了 dataless 头/物理大小的修正（待真机验证），工作区干净、与 `origin` 同步。
2. **主线仍只有一个：下载完成后文件变 0 B。** 上一手最后一次真机采样是 `c83253e8`（不含 `a7745374`），所以当时 `0xc0284a20` 仍返回 `ENOTDIR`、`F_MOVEDATAEXTENTS` 等仍未实现，这些现象**不能直接用来判断当前 HEAD 的行为**。
3. 最新 CI 产物 `iDroid-a770e01e` 已包含 `a7745374`，但用户实测"仍然不行"，且**没有回传这一版的 `ikernel.log` / `appstore_diag.log`**。在没有这版日志之前，继续改内核只能是猜测，违反"不要盲改、不要盲回退"。
4. 本机（`C:\temp\idroid_t`）**没有 `adb`、没有连接设备、没有任何本分支的实机日志**，因此本轮无法自行完成取证书；本轮交付是把状态、证据缺口和取证脚本固定下来。
5. `patch/icloud-appstore-port` 仍停在 `b3e548cf`，落后当前 HEAD **1601 个提交**，收尾前必须用临时 worktree 刷新（见第九节）。

## 一、仓库快照（本机已核实）

| 项 | 值 |
| --- | --- |
| 本地仓库 | `C:\temp\idroid_t\iDroid` |
| 分支 | `feat/icloud-appstore-port`，跟踪 `origin/feat/icloud-appstore-port` |
| HEAD | `a6151393`（tests: update kevent host-test Knote size and stubs，2026-12-21） |
| 工作区 | 干净（`git status --porcelain` 为空） |
| 上游合并基 | `40914818`（merge commit `4f43fff3`） |
| 旧补丁分支 | `origin/patch/icloud-appstore-port` = `b3e548cf`，`HEAD` 领先它 1601 个提交 |
| 本地检查 | `git diff --check` 通过；`check-pr-hygiene.py --patches-only` 通过（3 series / 150 patches） |
| 交接记录、未复核 | CI run `50858764496`，产物 `iDroid-a770e01e`；实机"仍不行"的反馈 |

`check-pr-hygiene.py --base 40914818 --head a6151393` 的 DCO 检查为 **ok（158 commits）**；SPDX 报错全部来自历史遗留的 MIT / MPL-2.0 文件（`guest/store/fishhook.*`、`scripts/apns/*`、`tools/sapd/*`），与本次改动无关，也与上一手描述一致。

## 二、不要回退的已验证能力

以下在 12-20 前的实机上已经通过，除非有新的、可复现的反证，不要为了排查 0 B 去回退：

- App Store 登录 / 2FA / 条款 / `.heic` / FairPlay 自动解密（`.cred`）。
- APNs（`apsd`）独立推送、iCloud Photos。
- `identityservicesd` / `findmydeviced` / `findmylocated` / `itunescloudd` 的基础 200。
- `NSFileProviderErrorDomain:-2008`、`0xc0204a5f` 驱逐、`bird` migrate/init 200。
- Files / QuickLookUIExtension 在 ImageIO+0x4be0 的 SIGBUS、`0x80104a39` 目录调用 `err=22`。
- `c83253e8` 之后 `wharf/wharf/propagate` 从 46 降到 0，`wharf/wharf/ingest` 与 `delete` 为空，`0x80084a02 err=20` 消失，`wharf -> clouddocs (fl=0x4, err=0)` 能走通。

明确**不是回归**、不要回退的提交：`6a4a2f52`、`0b5d64d4`、`626ea4c9`、`7077b58c`。0 B 在 `e38f5b31`（一个纯日志提交）时就已存在；历史最后一次确认完整下载是 `99274182` 时期的 885,039 B JPEG。

## 三、当前 HEAD 里实际落地的修复

### 3.1 `a7745374`：APFS / fcntl / SA_RESTART / jetsam（5 files，+564/−92）

| 位置 | 行为 |
| --- | --- |
| `kernel/proc.cpp:1758`、`:1774` | `shed_tier()` 先看 `is_protected_daemon()`；`kCore[]` 加入 `LocalStorageFileProvider`，避免 jetsam 杀掉 `iCloudDriveFileProvider.appex` |
| `kernel/trap.cpp` | 为缺失的文件/锁 syscall 补 `SA_RESTART`；**刻意排除** 8 个 `B_open*` / `B_guarded_open*`，避免 `O_CREAT\|O_EXCL\|O_EXLOCK` 被中断重启后误报 `EEXIST` |
| `kernel/bsd.cpp:1431` 起 | `F_MOVEDATAEXTENTS`(69)：支持 `O_WRONLY` / `/proc/self/fd/N`、EINTR/短写重试、拒绝 `O_APPEND`、校验逻辑大小（拒绝未物化源/非空目标），中途 `nr==0` 报 `EIO_`，失败回滚恢复目标 flags 与 decmpfs |
| `kernel/bsd.cpp:1552` 起 | `F_TRANSFEREXTENTS`(110)：参数与同设备 `S_ISREG` 可写校验后返回 0 |
| `kernel/bsd.cpp:1585` 起 | `F_MAKECOMPRESSED`(80)：要求 dataless 头且 `cmp_type == 0x80000001`、校验 `write_gen_count`（不匹配 `ESTALE_`）、回滚不写悬空 decmpfs、`st_size==0` 跳过 `futimens` |
| `kernel/bsd.cpp` F_FLUSH_DATA(40) | 校验后的 no-op |
| `kernel/bsd_fs.cpp` `clone_entry` | 回退拷贝补 EINTR/短写重试，0 字节写报 `EIO_` |
| `kernel/bsd_fs.cpp:4618` | `0xc0284a20` 修正 40 B 布局（`+0x00` flags 保留），0 B 的 dataless 常规文件按 `decmpfs.usz` 求和 |
| `kernel/bsd_fs.cpp:4678` | `0x80084a02`：非目录 `w==0` 返回 0，`w!=0` 返回 `EINVAL_`（不再 `ENOTDIR`） |
| `kernel/bsd_fs.cpp` | `0xc0044115` path 调用 `EINVAL_` / fd 调用 `check_buf(4)` 后 0；`0xc0084a44`/`0x40084a47`/`0x40304a6d` 的 16 B/6 字段布局；`0x40104a7b` 返回 `ENOTSUP_`；`0xc0204a5f` 写 `bytes_freed` 并删 `user.idroid.purgeable`；`0xc0084a5e`/`0xc0e84a70` 清零输出 |

### 3.2 `c83253e8`、`4cd8b16b`、`f8840e2e`、`a6151393`

- `c83253e8`：`0x80084a02` 允许常规文件 `w=0`，此后该 errno 噪声消失。
- `4cd8b16b`：`rw_bgst_is_drive_sync_id()` / `rw_das_boot_time_should_override()`（`guest/store/store_logic.h:1911`、`:1929`）放宽到 `com.apple.bird.` / `clouddocs` / `CloudDocs` / `fileproviderd` / `ckdiscretionaryd.com.apple.bird` / `CloudKit` / `cloudkit`，仍排除 analytics/telemetry/`.gc`；`rw_fp_log_sql_prep()` 改用 `strnlen(zSql, lim)`，bind/finalize 钩子加 `g_is_fileproviderd` 门。
- `f8840e2e`：删掉重复的 `com.apple.passd` label。
- `a6151393`：只改 `tests/host/kevent*`，适配上游 Knote 尺寸与 stub，无运行时行为。
- `7408663c`：`read_dataless_decmpfs_hdr()` 在 `st_size > 0` 时不再把 dataless 头当成真相；`F_MOVEDATAEXTENTS` 允许 0 字节的 dataless 目标；新增限量 `stale dataless hdr` 日志。根因分析见 [icloud-drive-root-cause-review-2026-12-23.md](icloud-drive-root-cause-review-2026-12-23.md)。

### 3.3 合并 `4f43fff3` 保留的不变量

11 处冲突的解决要点：移除上游 `40aed298` 在 `com.apple.decmpfs` 处理前的提前 `ENOTSUP_` 返回；`kernel/ipc.cpp` 重排 `struct Msg`（树内断言是 `sizeof(Msg) <= 112`，见 `kernel/ipc.cpp:107`，与交接里"== 112"的措辞略有出入，但不影响行为）；`scripts/test_host_wrapper.py` 补齐 `EXPECTED_HOST_ORDER`；`tools/fwprep/data_test.go` 适配第 4 参数；`anisettedJob()` 的 `ThrottleInterval` 改 `uint64(1)`；Adreno patch rebase 到 `metal2vulkan` pin `e57bd01c`、`reims-vgpu` pin `e343e4c1`。

## 四、0 B 的现场与两种互斥解释

### 4.1 `c83253e8` 采样到的确定序列

`cloudd -> bird -> fileproviderd` 已经拿到并写下完整字节（如 21408 B / 14172 B），随后 `fileproviderd` 在持有源/目标 fd 时依次：

1. `0xc0284a20` 返回 `ENOTDIR`（当时 40 B 布局未修）；
2. `ftruncate(fd, 0)`（日志 `ikernel: ftruncate clear_dl`）；
3. `fsetxattr(com.apple.decmpfs, opts=0, len=36)`，头里 `usz=0`；
4. 最终文件 0 B、`fl=0x40`、悬空 `user.com.apple.decmpfs usz=0`、`metadata_size=0`、`metadata_physical_size=4096`、`metadata_is_dataless=0`、`metadata_is_evictable=327684`；
5. `bird` 报 `BRCloudDocsErrorDomain:115`（reschedule download）→ `CKErrorDomain:20` → `NSCocoaErrorDomain:3072`（download was cancelled）。

关键点：**第 2、3 步是"把目标重置成 dataless 占位符"的形状，不是"写入内容"的形状。** 这说明 `fileproviderd` 在写完之后主动回滚了目标，而不是内核把已写入的字节丢了。

### 4.2 两种解释，和区分它们所需的证据

| 解释 | 机制 | 需要的证据 | 如果成立，改哪里 |
| --- | --- | --- | --- |
| A. 回滚由"前一个 fsctl 失败"触发 | `0xc0284a20` / `0x80084a02` / `F_*EXTENTS` 仍有一处返回错，`fileproviderd` 放弃并重置占位符 | `a770e01e` 日志里 `fpd fsctl default`、`fpd post_trunc`、`fpd fcntl F_MOVEDATAEXTENTS` 的 `err` 是否已为 0 | 只补仍然报错的那一个调用；不要再动已修好的 |
| B. 回滚是 `fileproviderd` 的正常收尾，`ikernel` 的 `clear_dl` 语义改变了它的判断 | `ftruncate` 时 `ikernel` 主动清 `UF_COMPRESSED`+`com.apple.decmpfs`（`kernel/bsd_fs.cpp:3348` → `kernel/darwin.cpp:387`），`fileproviderd` 随后按"非 dataless"重新写 `usz=0` 头 | `ftruncate clear_dl` 的 `fl_before`、紧随其后的 `fpd decmpfs ... usz=0`、以及 `fpd post_trunc` 里是否出现 `setxattr`/`removexattr`；对照 XNU 在 dataless 文件上 `truncate` 的行为 | 讨论是否应在 `truncate` 前物化，或保留 dataless 头仅改大小，而不是静默清标志 |

这两条不互斥，可能同时存在；但**先看 A**，因为 A 是上一手已经动手修的部分，验证成本最低。

## 五、树内已有的限量诊断（全部 `logf`，不依赖 `--log` 掩码）

`logf()` 是无条件输出（`kernel/log.h:37`；`ILOG` 才受 `--log` 控制），所以第一轮取证**不需要**写 `files/ikernel.args`。所有采样都有条数上限（16 或 24 条），不会刷爆日志。

| 日志前缀 | 位置 | 触发条件 | 上限 |
| --- | --- | --- | --- |
| `ikernel: ftruncate clear_dl exe=... before_sz=... len=... fl=...` | `kernel/bsd_fs.cpp:3354` | 任意进程 `ftruncate` 一个 `UF_COMPRESSED` 常规文件 | 16 |
| `ikernel: fpd post_trunc #n ...` | `kernel/trap.cpp:189` | `fileproviderd` 触发 `clear_dl` 后，记录随后 16 条关键 VFS/fsctl/fcntl/xattr 调用 | 2 次 × 16 |
| `ikernel: fpd fcntl F_MOVEDATAEXTENTS ... err=` | `kernel/bsd.cpp:1431` | `fileproviderd` 调用 F_MOVEDATAEXTENTS | 16 |
| `ikernel: fpd fcntl F_TRANSFEREXTENTS ... err=` | `kernel/bsd.cpp:1552` | 同上，F_TRANSFEREXTENTS | 16 |
| `ikernel: fpd fcntl F_MAKECOMPRESSED ... req_gen=... cur_gen=... err=` | `kernel/bsd.cpp:1590` | 同上，F_MAKECOMPRESSED | 16 |
| `ikernel: fpd fcntl default cmd=... fd=... arg=...` | `kernel/bsd.cpp:1856` | `fileproviderd` 的未实现 fcntl | 16 |
| `ikernel: fpd fsctl default ... req=... ('J' 32 40B) ...` | `kernel/bsd_fs.cpp:4532` | `apfs_fsctl` 未命中后的 fsctl | 24 |
| `ikernel: fpd bsd ENOSYS n=... (...)` | `kernel/bsd.cpp:4759` | `fileproviderd` 的未实现 BSD syscall | 16 |
| `ikernel: fpd rename early_err stage=... fl=... err=` / `fpd rename fl=... err=...` | `kernel/bsd_fs.cpp:3100`、`:3161` | `rename*` 早期失败 / 完成 | 16 |
| `ikernel: fpd unlink err=... flags=...` | `kernel/bsd_fs.cpp:3085` | `com~apple~CloudDocs/` 下的 unlink | 16 |
| `ikernel: fpd/fp decmpfs ... usz=... valid=... type_ok=...` | `kernel/bsd_fs.cpp:3923`、`:3932` | decmpfs xattr 写入（含 `usz=0` 专项） | 24 + 24 |
| `ikernel: fpd sync_root req=... root_id=...` | `kernel/bsd_fs.cpp:4610` | `0x40084a4a` 等 sync root 查询 | 16 |
| `ikernel: fpd getattrlist flags=...` | `kernel/bsd_fs.cpp:1507` | `fileproviderd` 的 `getattrlist` | 16 |
| `ikernel: fpd sandbox_check op=... result=... err=` | `kernel/bsd.cpp:4198` | sandbox 检查 | 16 |

`fpd post_trunc` 只对 `g_exe_path` 以 `/fileproviderd` 结尾的进程布防；扩展进程 `com.apple.CloudDocs.iCloudDriveFileProvider` 的调用在它的 fd 上发生，仍会被记录（因为发起者往往是 `fileproviderd`），但扩展自己发起的 syscall 不在布防范围。

## 六、实机取证 runbook（下一次拿到设备时按序执行）

### 6.1 准备

```powershell
adb devices
adb shell "run-as dev.idroid.panel cat files/ikernel.args"   # 有输出就先备份再删除
adb shell "run-as dev.idroid.panel rm -f files/ikernel.args"
```

确认设备上装的是 `iDroid-a770e01e`（或包含 `a7745374` 的更新包），并在 `Files -> iCloud 云盘` 复现一次：列目录、点开一个**未下载**的文件、等它下载/打开失败。

### 6.2 第一轮：不加重定向，直接取无条件日志

```powershell
$d = "C:\temp\idroid_t\logs\a770e01e"
New-Item -ItemType Directory -Force $d | Out-Null
adb exec-out "run-as dev.idroid.panel cat files/ikernel.log" | Set-Content "$d\ikernel.log" -Encoding utf8
adb exec-out "run-as dev.idroid.panel cat files/root/private/var/tmp/appstore_diag.log" | Set-Content "$d\appstore_diag.log" -Encoding utf8
```

```powershell
$pat = 'ftruncate clear_dl|fpd post_trunc|fpd fcntl F_|fpd fcntl default|fpd fsctl default|fpd bsd ENOSYS|fpd rename|fpd unlink|fpd (decmpfs|fp decmpfs)|decmpfs usz=0|fpd sync_root|fpd getattrlist|fpd sandbox_check|0xc0284a20|0x80084a02|jetsam.*FileProvider'
Select-String -Path "$d\ikernel.log" -Pattern $pat | ForEach-Object { $_.Line } | Set-Content "$d\drive_core.txt" -Encoding utf8
```

`appstore_diag.log` 先看这些串：`4099`、`EINTR`、`NSPOSIXErrorDomain:20`、`BRCloudDocsErrorDomain:81`、`BRCloudDocsErrorDomain:115`、`CKErrorDomain`、`3072`、`cancelled`、`MNP kept`。

### 6.3 第二轮：只有第一轮没抓到 `fpd post_trunc` 时才开 trap

说明"没走 `clear_dl` 触发点"，需要按 ino 抓上下文。`files/ikernel.args` 是**一行一个 argv**，写成 4 行：

```powershell
@'
--log
trap
--only
fileproviderd
'@ -replace "`r","" | adb shell "run-as dev.idroid.panel tee files/ikernel.args"
adb shell "run-as dev.idroid.panel cat files/ikernel.args"   # 必须是 4 行，不能粘连
```

确实需要 guest `stderr` / `os_log` 时，再补 `--guest-env` 和 `OS_ACTIVITY_DT_MODE=1` 两行（共 6 行）；它会显著放大日志，非必要不加。测完 `rm -f files/ikernel.args`。

### 6.4 数据库与 wharf 状态

路径相对 `Mobile Documents/`：

- `com~apple~CloudDocs/`（用户可见根，含 `user.idroid.sync_root`）
- `CloudDocs/session/db/server.db`、`client.db`
- `FileProvider/<domain>/database/db`
- `FileProvider/<domain>/wharf/wharf/`

（`files/root/private/var/mobile/Library/Mobile Documents` 是默认布局；若设备上 `ls` 不到，先确认 Data 卷根，不要凭路径猜。）

DB 是 WAL 模式，`.db`、`-wal`、`-shm` 要一起拉：

```powershell
$d = "C:\temp\idroid_t\logs\a770e01e"
$base = "files/root/private/var/mobile/Library/Mobile Documents"
adb exec-out "run-as dev.idroid.panel cat `"$base/CloudDocs/session/db/server.db`"" > "$d\server.db"
adb exec-out "run-as dev.idroid.panel cat `"$base/CloudDocs/session/db/server.db-wal`"" > "$d\server.db-wal"
adb exec-out "run-as dev.idroid.panel cat `"$base/CloudDocs/session/db/client.db`"" > "$d\client.db"
adb exec-out "run-as dev.idroid.panel cat `"$base/CloudDocs/session/db/client.db-wal`"" > "$d\client.db-wal"
```

（`-wal` / `-shm` 不存在时跳过，不要为此报错中断。）

```text
sqlite3 server.db ".tables"
sqlite3 server.db "select count(*) from server_items;"
sqlite3 client.db "select count(*) from client_items;"
sqlite3 client.db "select count(*) from client_unapplied_table;"
sqlite3 client.db "select apply_kind, throttle_state, retry_count, count(*) from client_unapplied_table group by 1,2,3;"
sqlite3 client.db "select count(*) from client_sync_up;"
```

`everCaughtUp` / `nextRank` 所在表名上一手没有记录，先用 `.tables` 实查，不要照抄表名。`FileProvider/<domain>/database/db` 里查 `FP_throttle`、`FS_throttle`、`FP_snapshot`、`FS_snapshot` 的 `jt`/`rc`/domain 错误码分布。

## 七、判定树

| 观测 | 结论 | 下一步 |
| --- | --- | --- |
| `0xc0284a20` 在 `a770e01e` 上 `err=0`，且文件不再变 0 B | `a7745374` 已解决 | 转验证列目录完整性 / 开关重建，不再动这条路径 |
| `0xc0284a20` 仍 `ENOTDIR` | 调用对象确实不是目录，或 fd 解析错 | 看 `fpd fsctl default` 的 fd/ino 与 `fstat` 结果，确认是 wharf 中的常规文件还是目录 |
| `fpd post_trunc` 里出现 `setxattr(decmpfs)` 且 `usz=0` | 解释 B 成立或部分成立 | 对照 `ftruncate clear_dl` 的 `fl_before`，评估 `truncate` 是否应保留 dataless 语义 |
| `fpd fcntl F_MOVEDATAEXTENTS ... err!=0` | 仍有 extents 语义缺口（源/目标 flags、大小、O_APPEND 校验） | 按 errno 定位校验分支，不要放宽成无条件 0 |
| `fpd fsctl default` 出现新 `req=` | 还有未实现的 APFS ioctl | 先按 `_IOW/_IOWR` 尺寸补布局，再决定返回值 |
| `fpd bsd ENOSYS` 出现 | 还有未实现的 syscall | 按 `bsd_name` 补，并加 host test |
| 第一轮完全没有 `post_trunc` | 0 B 不是 `clear_dl` 路径 | 用 6.3 的 trap 按 ino 抓前后 50 行，找真正的 truncate/rename 点 |
| `bird` 仍 `everCaughtUp=false` / `client_unapplied_table` 重试 | 同步未完成与 0 B 可能是两个问题 | 单独看 `CKInternalErrorDomain` / `CKErrorDomain` 与 `BRCloudDocsErrorDomain:81`，不要混在文件物化里改 |

判定顺序固定为：**先确认 0 B 是否还在 → 再确认是哪一步返回错 → 最后才改代码**。任何"看起来像"的 syscall 都要有日志里的 errno 或调用序列支撑。

## 八、验证命令与本机限制

Linux/arm64 环境（CI 或设备宿主）：

```sh
scripts/build.sh
c++ -std=gnu++20 -O2 -Wall -Wextra -Werror -fsanitize=address,undefined -fno-exceptions -fno-rtti -I. tests/host/storetest.cpp -o /tmp/storetest && /tmp/storetest
tools/fwprep/with-apfs.sh test ./...
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/check-pr-hygiene.py --patches-only
git diff --check
```

kevent host test 需要用 NDK arm64 clang++ 链接 `tests/host/{keventactivetest,keventidletest,signalkevtest,keventservicetest,keventdeletetest}.cpp`；x86_64 宿主不能直接编 `trap.h`/`signals.h`。

本机（Windows）现状：

- 没有 `adb` / platform-tools，也没有连接设备，无法取任何真机日志。
- 没有 arm64 Linux 构建环境（WSL 访问被拒），`scripts/build.sh`、`storetest`、`fwprep test` 均未在本机执行。
- 能执行的只有 git 检查与 `check-pr-hygiene.py`（`py -3` 可用）；已通过。
- 仓库位于 `C:\temp\idroid_t\iDroid`，属主是 Administrators，git 命令需带 `-c safe.directory=...` 或设置 `GIT_CONFIG_*` 环境变量，不要为此改全局配置。

## 九、收尾清理清单（只在真机通过后做）

1. 删 `kernel/darwin.h:174` 的 `g_fpd_post_trunc_left`、`kernel/trap.cpp:139-195` 的布防块、`kernel/bsd_fs.cpp:3354-3364` 的 `clear_dl` 日志与 arm 逻辑。
2. 删 `kernel/bsd.cpp` / `kernel/bsd_fs.cpp` 里 `fpd fcntl` / `fpd fsctl default` / `fpd bsd ENOSYS` / `fpd rename` / `fpd unlink` / `fpd decmpfs` / `fpd sync_root` / `fpd getattrlist` / `fpd sandbox_check` 的临时 `logf`（保留失败专用的 `fail_log` 语义）。
3. 删 `guest/store/inject_store26.m` 的临时 SQLite/JSON 钩子与 `rw_fp_install_evict_diag_hooks`（`inject_store26.m:6518`），以及 `scripts/build-store.sh:170` 为此加的 `-lsqlite3`（若不再需要）。
4. 删除临时 `fpd` `ENODATA` purgeable fallback。
5. 更新 `docs/icloud-appstore-pitfalls.md` 与 `docs/icloud-appstore-progress.md`；本文件保留为 2026-12-23 快照，或在收尾时并入 progress。
6. 用临时 git worktree 刷新 `patch/icloud-appstore-port`（不要切主工作区；打包 zip 排除 `.git` 指针文件）。
7. 视需要恢复 #2 Music / #3 Find My。

## 十、硬约束

- 新文件第 1 行 `SPDX-License-Identifier:`；每次提交 `git commit -s`。
- 严禁提交 Apple 二进制 / 反汇编 / plist / 固件、Apple ID 邮箱 / DSID / authToken / cookie、不必要的文件名。
- `apple-auth`、`nx789j-hakios-ios26` 只读参考；不得把 MPL-2.0 / APSL 代码拷入 GPL-3.0-or-later 的 iDroid。
- GPU 改动走 `work/src/` 的 `idroid` 分支 + `scripts/gpu-sources.sh save`，不要提交 `work/`、`build/`。
- 若 `.git/sequencer/` 有残留，保持不动。
- Android toybox：`grep -aE 'a|b'`，不要用 `\|`；避免 `find -ls`、`getfattr -m/--only-values`；PowerShell 下 `2>/dev/null` 要写在 Android 双引号命令内部。

## 十一、pyfairplay 评估（2026-12-23）

**结论：对当前的 iCloud Drive 0 B、App Store、Music 三条线都没有直接帮助，现在不值得投入。**

它是什么：`C:\temp\idroid_t\pyfairplay` 是一个纯 Python 的 FairPlay Streaming（FPS）SPC/CKC 客户端，外加一个 `unshackle` DRM 插件适配层。它用应用证书 + 资产 URI 生成 SPC，把 licence server 返回的 CKC 解成 content key / IV（`pyfairplay/session.py`、`_protocol/spc.py`、`_protocol/ckc.py`），不加载 Apple 二进制，协议常量固定在 `_data/parameters.py`。

为什么帮不上：

- **iCloud Drive 0 B** 是 FileProvider / APFS 物化问题，整条链路不经过 FairPlay（见第四、五节）。
- **App Store** 已经走通的两条路是 `credential.bin` + `redwood_fpdec`（本地 16 B 凭证解密，见 [fairplay-credential-relay.md](fairplay-credential-relay.md)）和 `sapd` 的 SAP/Mescal 签名（Unicorn 里跑 Apple CoreFP）。前者不是 SPC/CKC，后者是 SAP，不是 FPS。
- **Music** 剩余的是 `ICFPSAPContext`（SAP）和 `SonicKit` 硬件 FairPlay；pyfairplay 不实现 SAP/Mescal，也没有 `fairplayd` XPC 或硬件身份。

什么时候才有用：以后若要做 FairPlay HLS（例如 Apple TV / 预览流）的 host 侧取密钥、或验证抓到的 SPC/CKC 结构，可以把它当参考实现/测试工具。但 iDroid 是 iOS 用户态，guest 里没有 Python，不能直接把库塞进去；真要用得移植成 C/arm64e 并替换 guest 的 `fairplayd` 路径，成本远高于当前主线。

许可证：`pyfairplay` 树内没有 LICENSE / SPDX 头，`git log` 只有本地提交、没有 remote，默认不是 GPL-3.0-compatible。**不能把代码拷进 iDroid**；只能作行为参考，或由作者显式加兼容许可证后再谈复用。

## 十二、待办

- [ ] 拿到 `iDroid-a770e01e`（或更新包）的 `ikernel.log` + `appstore_diag.log`，按第六节生成 `drive_core.txt`。
- [ ] 用第七节判定树给出唯一结论：A（仍有调用报错）还是 B（`clear_dl` 语义问题）。
- [ ] 只改被日志证明的那一处；改完跑 `scripts/build.sh` + `tests/host/storetest.cpp` + `fwprep test ./...`。
- [ ] 真机复验三件事：列目录完整、下载不是 0 B、开关 iCloud Drive 能重建。
- [ ] 通过后再做第九节清理与 patch 分支刷新。
