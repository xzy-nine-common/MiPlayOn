# FusionPlay Rust 库

纯 Rust 的小米妙播（MiPlay）与 AirPlay、DLNA 音频接收库仓库，包含库 crate、构建依赖与许可证文件。

## 仓库结构

```text
src/
  AirPlayReceiver.Core/       AirPlay、DLNA、音频与主机侧核心（cdylib + rlib，含独立二进制目标）
  FusionPlay.MiPlaySdk/       小米妙播协议、发现、控制与媒体接收 SDK（rlib）
  FusionPlay.AndroidIfAddrs/  Android 5 兼容网络接口适配，SDK 与核心的路径依赖
vendor/shairplay/             带本地修复的上游 AirPlay 实现，airplay-receiver-core 的路径依赖
```

SDK 的能力边界、支持目标、身份存储与宿主接入说明见
[src/FusionPlay.MiPlaySdk/README.md](src/FusionPlay.MiPlaySdk/README.md)。

## 构建与测试

需要支持 Rust 2024 edition 的工具链。`AirPlayReceiver.Core` 默认工具链与目标由
`src/AirPlayReceiver.Core/rust-toolchain.toml` 与 `.cargo/config.toml` 指定。

```powershell
cargo check --manifest-path .\src\FusionPlay.MiPlaySdk\Cargo.toml --all-targets --locked
cargo test --manifest-path .\src\FusionPlay.MiPlaySdk\Cargo.toml --locked
cargo clippy --manifest-path .\src\FusionPlay.MiPlaySdk\Cargo.toml --all-targets --locked

Set-Location .\src\AirPlayReceiver.Core
cargo check --locked
cargo test --locked
Set-Location ..\..
```

宿主项目通过路径依赖引用 SDK：

```toml
fusionplay-miplay-sdk = { path = "path/to/FusionPlay-Android/src/FusionPlay.MiPlaySdk" }
airplay-receiver-core = { path = "path/to/FusionPlay-Android/src/AirPlayReceiver.Core" }
```

## 协议与商标说明

本项目仅为网络互操作实现，不包含或调用小米、Apple 或其他厂商的私有运行库、账号服务或设备证书。AirPlay、Apple、小米、妙播、DLNA 等名称及商标归各自权利人所有，本项目与这些厂商没有隶属或官方认证关系。

## 许可证

FusionPlay 原创源码使用 [GNU Affero General Public License v3.0](LICENSE)，SPDX 标识为 `AGPL-3.0-only`。项目内第三方组件继续适用各自许可证，详情见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与对应依赖源码或元数据。
