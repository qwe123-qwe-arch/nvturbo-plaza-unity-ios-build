# NV Turbo 广场 Unity iOS 构建

- 工程源：`NVTurboPlazaUnity`（包名 `com.nvturbo.plaza`，Unity 6000.0.30f1）。
- 流程：Linux 版 Unity 编辑器加装 `iOS Build Support` 导出 `Unity-iPhone.xcodeproj`，再由本仓库 GitHub Actions 的 macOS 15 Intel runner 用 Xcode 编译未签名 IPA。
- 产物：Releases 中 `build-<run>` 的 `NVTurboPlaza-V1.0.0-unsigned.ipa`，使用 Sideloadly / AltStore / 企业签安装。
- Xcode 工程 zip 通过 CDN 分片下载（流程文件里带 md5 校验）。
- 已从生成的 pbxproj 移除 Linux 本机 `usymtool` 路径，并裁掉未使用的 `deploy_arm64`（Intel runner 用 `deploy_x86_64`）。
