# Matrix 测试问题记录

## 001 · Windows 设备显示已绑定，Gateway 未启动

| 项目 | 记录 |
| --- | --- |
| 测试环境 | Windows，VisualLogic 1.3.212，主窗口 Matrix，设备 M2 |
| 状态 | 退出并重新启动 Matrix 界面后仍复现，待排查 |

### 查看步骤与现象

1. 启动已安装的 VisualLogic，进入 Matrix → Local Hand。
2. 查看设备 M2，卡片显示 `Bound to your account`（已绑定到当前账号）。
3. 在同一页查看 Gateway，状态为 `Not running`，详情显示以下报错。

```text
matrix: ownership receipt does not name this native gateway and Worker scope
```

![Local Hand 页面显示 M2 已绑定，Gateway 未运行，并给出 ownership receipt 报错](test-screenshots/001-gateway.png)

**预期结果**　Gateway 启动，Local Hand 页面显示 `Running`。

**关联现象**　打开 AI Resources，完整资源检查连接 `127.0.0.1:9209` 时被拒绝（Windows 错误 10061）。同页的 CLI 扫描显示 `0 found`。

**安装独立 CLI 前的 CMD 对照**　`where.exe codex` 找不到文件，`codex --version` 提示无法识别命令。安装后的对照见问题 002。

**测试影响**　完整 AI 资源检查未完成。云端 Task 通过 M2 读写工作区文件的用例受阻，尚未执行。

**复测标准**　在 Local Hand 点击 `Retry` 后，确认 Gateway 显示 `Running`。随后在 AI Resources 重新扫描，核对完整资源检查能否完成。最后从云端 Task 选择 M2 和已授权的测试目录，写入并读回测试文件，在 Windows 上核对文件内容。

**重启复核**　通过 Matrix → Quit Matrix interface 退出，再从 Windows 已注册的 VisualLogic 入口启动。界面进程由 PID 14804 更换为 22308，后台模块按产品退出提示继续运行。M2 仍显示已绑定。Gateway 自动从 `Starting…` 转为 `Not running`，再次显示上述 ownership receipt 报错。

![重启后 M2 仍已绑定，Gateway 再次报相同错误](test-screenshots/001-restart-gateway.png)

## 002 · 安装 Codex CLI 后，运行中的 Matrix 重新扫描仍显示 0 项

Windows，VisualLogic 1.3.212，设备 M2。

1. 在 Matrix 已运行的情况下安装独立 Codex CLI。
2. 使用当前系统和用户 PATH 启动 CMD。执行 `where.exe codex` 得到 `C:\Users\liang\AppData\Local\Programs\OpenAI\Codex\bin\codex.exe`，执行 `codex --version` 得到 `codex-cli 0.172.0`。
3. 在原 Matrix 窗口点击 **AI Resources → Rescan**，等待扫描完成。

**预期**　CLI 列表显示 Codex。

**实际**　CLI 栏显示 `AI command-line tools 0 found · Scan complete`。同页的完整资源检查仍报 Gateway 连接被拒绝（10061，见问题 001）。

![AI Resources 页面显示 CLI 扫描已完成、检出 0 项，下方资源检查报告错误 10061](test-screenshots/002-cli-scan.png)

**重启复核**　重新启动 Matrix 界面后进入 AI Resources，页面自动扫描并显示 `1 found · Scan complete`。Codex 路径与 CMD 对照一致，版本为 `v0.172.0`。本轮重启后检出通过；安装 CLI 后在原界面点击 Rescan 显示 0 项的现象见上图。当前仍显示 `sign-in not checked`，完整资源检查仍报 10061。实际模型调用尚未验证。

![重启后 Matrix 扫描完成，检出 Codex v0.172.0，登录状态未检查](test-screenshots/002-restart-cli.png)
