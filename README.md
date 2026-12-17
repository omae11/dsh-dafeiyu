# dsh大肥鱼自用版

基于 [sandy1317/sandy-ai](https://github.com/sandy1317/sandy-ai) 的 **DSH懒人版 1.6.1** 安装包修改而来的个人自用版，把内核升级到了 **DeepSeek Harness 0.3.0-rc.3**。

> 这是第三方整合软件的个人修改版，**不是 DeepSeek 官方产品**，也不是 sandy1317 的官方发布。软件使用 DeepSeek 的模型；与深度求索公司没有关联。

## 下载

- [最新 Release](https://github.com/omae11/dsh-dafeiyu-zibanyong/releases/latest) → 附件 `DSH-lazy-0.3.0-rc.3.zip`（约 560 MB）
- 同一 Release 提供 `SHA256SUMS.txt`
- 仓库里的 [SHA256SUMS.txt](SHA256SUMS.txt) 也是这个安装包的校验值

GitHub 对普通 Git 文件有 100 MB 的上限，所以安装包作为 Release 附件发布，没有放进 Git 历史。

## 本版改了什么

| 组件 | 上游 1.6.1 | 本自用版 |
| --- | --- | --- |
| DeepSeek Harness 内核 | 0.2.1-rc.2 | **0.3.0-rc.3** |
| Node.js | 24.15.0 | **24.23.0** |
| dsh-pet（桌宠） | 0.3.7 | **0.4.14** |
| dsh-im（飞书/QQ 等） | 5.3.0 | **5.14.1** |
| 外壳 | DSH懒人版 1.6.1 | 1.6.1（原版） |

- 内核升级到 0.3.0-rc.3 后自带 **Windows 原生 CUA**（`cua_run_code` / `自动电脑操作`）。
- 旧 dsh-pet 0.3.7 在 0.3.0 上会报 `ctx.connection.authenticatedUrl is not a function`；换成 0.4.14 后改用新的 `webserver/entry-url` 流程，桌宠正常出现。
- dsh-im 5.3.0 在 0.3.0 上加载失败；换成 5.14.1 后飞书长连接正常。
- 懒人版补丁适配：核心插件保护已写进 dsh-official-bundles；安装器不再使用在线 setup 补丁；安装空间检查改为约 2.4 GB；兼容性声明里加入了新版的 pet / im。
- 安装包在隔离目录做过全新安装测试：安装成功、配置能加载、服务能启动、桌宠窗口出现。

更细的记录见 [更新记录-0.3.0.md](更新记录-0.3.0.md)。

## 怎么安装

1. 下载 Release 里的 `DSH-lazy-0.3.0-rc.3.zip`，解压到文件夹（不要在压缩包里直接运行）。
2. 双击“① 双击安装.cmd”。在体检窗口里点 **“换个位置”** 可以选择安装目录。
   - 需要 Windows 10 / 11 64 位；
   - 位置必须是电脑自带的 NTFS 硬盘，路径用纯英文、数字、连字符（例如 `D:\HarnessAI`），不要中文或空格；
   - 需要约 2.4 GB 空闲空间。
3. 安装后第一次打开，按原版流程输入激活码，并登录自己的 DeepSeek 账号或填写自己的 API Key（激活码按上游说明领取，激活和聊天都需要联网）。

## 这个包里没有的东西

不含原电脑的 DeepSeek 账号 / API Key、激活令牌、聊天记录、记忆、设置，也不含后来额外安装的个人插件（例如 MiniMax 生图插件）。其他电脑要自行激活和登录。

## 注意

- 旧版“检查更新”是按上游 0.2.x 内核开发的，不认识这个手动升级的 0.3.0 内核。**不要用它来升级内核**，否则可能把内核覆盖或回退。后续内核更新让助手适配后再发。
- 上游 `sandy1317/sandy-ai` 仓库本身没有声明仓库级 LICENSE。这个仓库是个人自用修改版；如果要公开分发或给别人使用，请先确认上游和第三方组件的授权要求。
- 第三方组件的许可与来源见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。这份声明沿用安装包内上游 1.6.1 的写法，部分版本号仍然是上游版本；本版实际版本以上面的改动表为准，各组件的 LICENSE 文件随安装包分发。

## 上游与致谢

- [sandy1317/sandy-ai](https://github.com/sandy1317/sandy-ai)：DSH懒人版 1.6.1 安装包与说明
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)：内核（MIT）
- [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)：桌宠（MIT）
- [xmanrui/dsh-im](https://github.com/xmanrui/dsh-im)：IM 插件（MIT）
