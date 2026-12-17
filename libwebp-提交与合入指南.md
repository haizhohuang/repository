# libwebp 提交与合入指南（中文）

- 适用仓库：`webm/libwebp`（本地路径 `/Users/haizhohuang/Project/webm/libwebp`）
- 最后核实：2026-12-17
- 依据：仓库内的 `CONTRIBUTING.md`、`PRESUBMIT.py`、`codereview.settings`，WebM 官方 [Submitting Patches](https://www.webmproject.org/code/contribute/submitting-patches/)、[Chromium Gerrit Guide](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/gerrit_guide.md)，以及 chromium-review 与 Jenkins 上的实际记录。
- 规则会变化，动手前请以最新的 `CONTRIBUTING.md` 和 `PRESUBMIT.py` 为准。

---

## 1. 先说结论

**libwebp 不在 GitHub 上接受 PR。** GitHub 的 `webmproject/libwebp` 是只读镜像，仓库描述明确写着 "Mirror only. Please do not send pull requests."。

官方流程：

```
改代码 → 提交到本地分支 → git cl upload → Gerrit 评审（Code-Review +2）
        → CI 通过（Verified +1）→ 维护者合入 main
```

- 评审平台是 Gerrit：<https://chromium-review.googlesource.com>，项目 `webm/libwebp`，目标分支 `main`。
- Gerrit 里一次改动叫 **change / CL**（对应 GitHub 的 PR）；每个 change 有编号，页面地址形如
  `https://chromium-review.googlesource.com/c/webm/libwebp/+/8962968`。
- 你不能也不会自己点合并：获批准后由维护者（现在多数情况是自动流程）合入。

## 2. 相关地址

| 用途 | 地址 |
|---|---|
| 官方 Git 仓库 | <https://chromium.googlesource.com/webm/libwebp> |
| Gerrit 代码评审 | <https://chromium-review.googlesource.com>，项目 `webm/libwebp` |
| GitHub 镜像（只读） | <https://github.com/webmproject/libwebp> |
| 问题跟踪（BUG 号来源） | <https://issues.webmproject.org> |
| CLA 签署 | <https://cla.developers.google.com/> |
| CI（Jenkins） | <https://build.webmproject.org/jenkins/> |
| Gerrit 个人设置 | <https://chromium-review.googlesource.com/settings/> |
| 讨论邮件列表 | webp-discuss@webmproject.org |

## 3. 一次性准备

### 3.1 账号与协议

1. 用 Google 账号登录一次 <https://chromium-review.googlesource.com>，让 Gerrit 账号建立起来。
2. 签 CLA：<https://cla.developers.google.com/>。个人或公司版，一般签一次即可，其它 Google 项目通用。
3. 确认 Gerrit 账号里的邮箱与 `git config user.email` 一致（Settings → Email Addresses 可以添加并验证邮箱）。
   本机 libwebp 仓库已在仓库级配置为 `Haizho Huang <haizhohuang@gmail.com>`。

### 3.2 工具（本机已装好）

| 工具 | 本机状态 | 说明 |
|---|---|---|
| depot_tools | `~/depot_tools`，`~/.zshrc` 末尾已加 `export PATH="$PATH:/Users/haizhohuang/depot_tools"` | 提供 `git cl`、`gclient`、`ninja` 等；官方要求放在 PATH 末尾并使用绝对路径 |
| commit-msg hook | `libwebp/.git/hooks/commit-msg` 已存在且可执行 | 自动给提交信息加 `Change-Id`；Gerrit 必需 |
| shellcheck | `/opt/homebrew/bin/shellcheck`（0.12.0） | PRESUBMIT 检查 `*.sh` 用；缺了只给警告 |
| shfmt | `/opt/homebrew/bin/shfmt`（3.15.0） | 同上 |
| cmake / ctest | Homebrew | 构建与测试 |

在**另一台机器**上重做时：

```sh
# depot_tools
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git ~/depot_tools
echo 'export PATH="$PATH:$HOME/depot_tools"' >> ~/.zshrc   # 官方要求绝对路径、放 PATH 末尾
source ~/.zshrc

# Change-Id hook（在 libwebp 仓库根目录执行）
curl -Lo .git/hooks/commit-msg https://chromium-review.googlesource.com/tools/hooks/commit-msg
chmod u+x .git/hooks/commit-msg

# presubmit 需要的 shell 工具
brew install shellcheck shfmt
```

### 3.3 认证

- 目前本机仍在使用旧的 `.gitcookies`（全局 `http.cookiefile = ~/.gitcookies`）。它可以正常上传，但 depot_tools 会提示这种方式即将废弃。
- 建议迁移到新认证（需要浏览器登录，无法代做）：

  ```sh
  cd ~/Project/webm/libwebp
  git cl creds-check          # 向导：会备份并移走 ~/.gitcookies，配置 git credential 助手
  git credential-luci login   # 用浏览器登录 Google 账号
  ```

- 验证：`git ls-remote https://chromium.googlesource.com/webm/libwebp | head` 不弹凭据提示即成功。

## 4. 改代码

### 4.1 同步主干并建分支

```sh
cd ~/Project/webm/libwebp
git fetch origin
git switch -c my-change origin/main     # 分支名随意；基于最新的 origin/main
```

`origin` 指向 `https://chromium.googlesource.com/webm/libwebp`。**不要 push 到 origin/main**，你没有直接推送权限。

### 4.2 提交信息规则

硬性（PRESUBMIT 会报错）：

- **标题（第一行）不超过 65 个字符**（`_GIT_COMMIT_SUBJECT_LENGTH = 65`）。
  报错信息建议 **≤ 50 字符**、最多 65。以 `Revert` 开头的提交豁免。
- 标题后空一行，再写正文。正文行宽建议 ≤ 72 列（方便 `git log` 阅读）。PRESUBMIT 的 80 列检查只作用于 `.c`/`.h`/`.py`/`.sh` 等源码文件，不检查提交信息本身。
- 每个提交自动带 `Change-Id: I...`（由 commit-msg hook 生成），不要删、不要改。
- 修 bug 时在末尾加 `BUG: <问题编号>`（来自 issues.webmproject.org）。没有 bug 号可以省略。

**不要手动加 `PiperOrigin-RevId`。** 那是 Copybara 从 Google 内部 Piper 同步时自动加的。

真实合入的提交（`f9c8d433`）可以当模板：

```
Use vextq_s16 to swap halves in TransformPass_NEON

This modification reduces the number of method instructions by 4
without changing the functionality of that feature. ...
E1 is built from E_tmp by swapping its two 64-bit halves. ...

Change-Id: I0dce672faccc2580b3d229b6c73e3e89214687a4
PiperOrigin-RevId: 1041948649
```

（`PiperOrigin-RevId` 是你提交后自动加上的，你写提交信息时只到 `Change-Id` 为止。）

注意：你上一次的第一次上传失败，就是因为标题 73 个字符超了 65 的上限。改成 50 字符后通过。

### 4.3 代码风格与格式

来源：`CONTRIBUTING.md` 的 Code Style 一节和 `PRESUBMIT.py`。

| 项目 | 规则 |
|---|---|
| C 代码 | 基于 Google C++ Style Guide；用 `clang-format --style=Google` 格式化（仓库有 `.clang-format`，基于 Google 风格） |
| CMake | 用 `cmake-format -i`（配置在 `.cmake-format.py`） |
| Python | yapf（`.style.yapf`）+ pylint 2.7（`.pylintrc`） |
| Shell 脚本 | `shellcheck -x -oall -sbash`；`shfmt -i 2 -bn -ci -sr -kp` |
| 行宽 | 80 列（`_LIBWEBP_MAX_LINE_LENGTH = 80`） |
| 空白 | 不许 Tab、不许行尾空格、文件必须单一换行结尾、不许 CRLF |
| 文件名 | 改动里不能出现两个同名的 `.c` / `.h` 文件 |
| man 页面 | `man/*.1` 必须能通过 `man --warnings` 检查 |
| 首次贡献 | 惯例（Chromium 文档）：可在同一个补丁里把自己加进 `AUTHORS` |

格式化命令示例：

```sh
git cl format                                # 用 depot_tools 自带的 clang-format 格式化改动
clang-format -i --style=Google src/dsp/enc_neon.c   # 或者直接指定文件
```

### 4.4 构建与测试

```sh
cmake -B build -S . -DWEBP_BUILD_CWEBP=ON -DWEBP_BUILD_DWEBP=ON -DWEBP_BUILD_TESTS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure
```

- `-DWEBP_BUILD_TESTS=ON` 会启用单元测试（首次配置会联网拉取 googletest / abseil）。
- `-DWEBP_BUILD_FUZZTEST=ON` 可构建 fuzz 测试，参见 `tests/README.md`。
- CI 会覆盖多种架构/编译器（见 `infra/compile.sh`），改动注意可移植性。
- 测试向量库：<https://chromium.googlesource.com/webm/libwebp-test-data>。

## 5. 本地自检

```sh
git cl presubmit
```

它运行和 CI 相同的 PRESUBMIT 检查：提交标题长度、重复文件名、行宽、空白、Python 格式、pylint、man、shellcheck/shfmt 等。

- `** Presubmit Warnings: N **` 一般不阻塞（例如没装 shellcheck）；
- `** Presubmit ERRORS: N **` 必须处理，修完再上传；
- 通过时最后一行是 `presubmit checks passed.`。
- C 的 `clang-format` 由 Jenkins 的 `libwebp__patch_check` 任务检查（在 CI 日志里能看到 `clang-format check passed.`）。

## 6. 上传评审

```sh
git cl upload
```

- 首次上传可能会打开编辑器让你确认/编辑描述；上传后终端会打印评审链接，也可以用 `git cl issue` 查看。
- 等价的官方手动命令（`CONTRIBUTING.md` 里写的）：

  ```sh
  git push https://chromium-review.googlesource.com/webm/libwebp HEAD:refs/for/main
  ```

- 上传后**一定要到 Gerrit 页面添加 reviewer 并点击 "Start Review"**（Chromium 文档特别强调：不做这一步没人会看你的改动）。
  本仓库常见维护者：James Zern、Vincent Rabaud、Maryla Ustarroz-Calonge、Yannis Guyon（可在 Gerrit 上按 `src/dsp` 等目录选人）。
  也可以在 `git cl upload -r someone@example.com` 时顺带加 reviewer。

## 7. CI 与评审规则

上传后 Gerrit 自动触发 Jenkins：

- `libwebp__commit_trigger` → 触发 `libwebp__patch_check`（presubmit、clang-format）、构建/测试等任务，还会做 ABI 检查（日志里有 `ABI check passed`）。
- CI 机器人 `WebM Builds <builds@webmproject.org>` 会投 `Verified +1 / -1`。
- 失败时点 Gerrit 消息里的 Jenkins 链接，看控制台日志定位。例如标题超长会显示：
  `The commit subject: '...' is too long! (73 characters)`。

合入条件（实际观察）：

1. CI `Verified +1`；
2. 至少一位维护者给出 `Code-Review +2`；
3. 所有评审意见已回复/解决。

如 #8962968 的经过：上传 → CI Verified+1 → Vincent Rabaud 评论后给 `Code-Review +2` → 约 45 分钟后 `Copybara Service` 把改动推入 main（`Change has been successfully pushed.`）。

## 8. 评审迭代

评审有意见时，不要另开 change，直接在同一个 change 上更新：

```sh
git commit --amend            # 修改内容或提交信息
git cl presubmit
git cl upload                 # 生成新的 patch set，编号递增
```

- 保持 `Change-Id` 不变（hook 会保留），同一个 change 才会收到新的 patch set。
- 一般不为了跟进意见而 rebase；需要 rebase 时单独上一个 patch set。
- 在 Gerrit 上回复评论并点 Resolved；CI 会重跑。
- **重开新 change 时记得 abandon 旧的。** 你上次就是这样：#8960968 被标记 ABANDONED，备注 "use .../8962968 by on merge"，新的 #8962968 随后合入。
- `git cl status` 看当前分支的评审状态；`git cl issue` 打开评审页面。

## 9. 合入之后

- 合入由维护者/Gerrit 完成，你不需要点 Submit。
- libwebp 从 2026-11 起大量改动经 Google 内部 Piper 同步：合入后你会在 main 上看到一个
  **committer 为 `Copybara-Service <copybara-worker@google.com>`**、提交信息自动多一行
  `PiperOrigin-RevId: <内部 CL 编号>` 的提交。这是自动添加的，不需要也不应该手工写。
- 你的这次改动在 main 上的落地提交是 `f9c8d433`（`Use vextq_s16 to swap halves in TransformPass_NEON`），
  `PiperOrigin-RevId: 1041948649`，作者仍是 `Haizho Huang <haizhohuang@gmail.com>`。
- 同步本地：

  ```sh
  git fetch origin
  git switch main
  git reset --hard origin/main     # 确认没有未提交改动后用；本地旧的提交 SHA 与合入后的 SHA 不同
  git branch -d my-change
  ```

  你的本地 main 早先比 origin/main 领先 1 个本地提交、落后 15 个提交（内容已合入，但 SHA 不同），直接以 origin/main 为准即可。

## 10. 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| `Presubmit Warnings: ... shellcheck ... No such file or directory` | 没装 shellcheck/shfmt（PRESUBMIT 探测工具是否存在） | `brew install shellcheck shfmt`（本机已装），或忽略该警告 |
| `The commit subject: '...' is too long (73 characters)` | 标题超过 65 字符 | `git commit --amend` 改短，再 `git cl upload` |
| `Verified -1 Build Failed` | CI 失败 | 点 Jenkins 链接看控制台日志；不要只看 Gerrit 上的红叉 |
| `email address ... is not registered in your account` | git 用的邮箱不在 Gerrit 账号里 | Gerrit Settings → Email Addresses 添加并验证该邮箱，必要时用 `git rebase -f` 改提交作者邮箱 |
| 出现 `.gitcookies` 即将废弃的 Warning | 旧 cookie 认证 | `git cl creds-check` 然后 `git credential-luci login` |
| 提交没有 `Change-Id` | 没装 commit-msg hook | 装 hook 后 `git commit --amend` |
| 上传后没人回复 | 没加 reviewer 或没点 Start Review | 在 Gerrit 页面完成这两步 |
| 推送被拒绝 / 无权限 | 错推到了 origin/main | 用 `git cl upload` 或 push 到 `refs/for/main` |

## 11. 提交前检查清单

- [ ] 分支基于最新的 `origin/main`
- [ ] 编译通过，相关测试通过（`ctest` / fuzz 测试）
- [ ] `git cl presubmit` 没有 ERROR
- [ ] 代码已按 clang-format 格式化；没有 Tab / 行尾空格 / 超 80 列
- [ ] 提交标题 ≤ 65 字符（最好 ≤ 50），正文讲清楚为什么
- [ ] 有 bug 时写了 `BUG: <编号>`
- [ ] 有 `Change-Id`，没有手写 `PiperOrigin-RevId`
- [ ] 已 `git cl upload`，并在 Gerrit 加了 reviewer、点了 Start Review
- [ ] CI Verified +1，评审意见已解决
- [ ] 合入后把本地 main 同步到 origin/main

## 12. 参考资料

- [libwebp CONTRIBUTING.md](https://chromium.googlesource.com/webm/libwebp/+/HEAD/CONTRIBUTING.md)
- [libwebp PRESUBMIT.py](https://chromium.googlesource.com/webm/libwebp/+/HEAD/PRESUBMIT.py)
- [WebM Project — Submitting Patches](https://www.webmproject.org/code/contribute/submitting-patches/)
- [Chromium Gerrit Guide](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/gerrit_guide.md)
- [depot_tools git-cl README](https://chromium.googlesource.com/chromium/tools/depot_tools/+/HEAD/README.git-cl.md)
- [Chromium macOS 构建说明（depot_tools 安装）](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/mac_build_instructions.md)
- [Google Open Source 术语表（Piper / Copybara）](https://opensource.google/documentation/reference/glossary)

## 附：本机已完成的配置（2026-12-17 检查）

- `~/depot_tools` 已克隆；`~/.zshrc` 最后一行 `export PATH="$PATH:/Users/haizhohuang/depot_tools"`
- libwebp 仓库 `.git/hooks/commit-msg` 已装（可执行）
- shellcheck 0.12.0、shfmt 3.15.0 已通过 Homebrew 安装
- 仓库级 git 身份：`Haizho Huang <haizhohuang@gmail.com>`（全局仍是旧的 `2649496393 <2649496393@qq.com>`，仓库级覆盖全局）
- 认证仍是旧的 `~/.gitcookies`（`http.cookiefile` 指向它），尚未跑 `git cl creds-check` 迁移
- 本地 main 与 origin/main 有分叉（ahead 1 / behind 15），合入后按第 9 节同步
