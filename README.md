# teledesk-build-image

TeleDesk Linux 构建环境镜像的独立构建仓库。

镜像发布到 Docker Hub：`teleac/ubuntu20.04`。

## 镜像内容

- Ubuntu 20.04（glibc 2.31 基线）
- gcc-10 / g++-10
- CMake 3.31.6
- Xmake 3.1.1
- Rust 1.95.0（rustup 1.28.2）
- PipeWire 0.3.48 构建 SDK（`/opt/teledesk-pipewire-sdk`）
- CUDA 12.6.3 头文件（来自 `nvidia/cuda:12.6.3-devel-ubuntu20.04`）
- Wayland 构建依赖

CUDA 只用于编译 TeleDesk 的 NVIDIA 抓屏零拷贝/NVENC 代码，运行时由 TeleDesk 动态加载 `libcuda`，不要求用户安装 CUDA Toolkit。

## 前置条件

1. Docker Hub 创建 **public** 仓库 `teleac/ubuntu20.04`。
2. 在本仓库的 `Settings → Secrets and variables → Actions` 配置：
   - `DOCKERHUB_USERNAME` = `teleac`
   - `DOCKERHUB_TOKEN` = Docker Hub Access Token（Read & Write）

镜像必须是 public，因为 TeleDesk 的构建 job 在 `container:` 级别拉取镜像，无法先执行 `docker login`。

## 构建

支持两种触发方式：

- Actions 页面手动 `Run workflow`，可指定 `teledesk_ref`（默认 `main`）。
- push 一个 `buildenv-*` tag。

流程：

1. 下载 `actele/TeleDesk` 指定 ref 的源码 tarball（不经过 git 协议，避免 SHA-256 仓库的兼容问题）。
2. 下载 `kunkundi/minirtc` 固定 commit 的 tarball，放入 `deps/submodules/minirtc`。
3. 在 `ubuntu-24.04` / `ubuntu-24.04-arm` 原生 runner 上分别构建 `linux/amd64`、`linux/arm64`。
4. 校验 Ubuntu 20.04、glibc 2.31、gcc-10、CMake、Xmake、Rust、CUDA 头文件。
5. 合并 manifest 并推送：
   - `teleac/ubuntu20.04:buildenv-cuda12.6.3-gcc10-cmake3.31.6-pipewire0.3.48-xmake3.1.1-rust1.95.0`
   - `teleac/ubuntu20.04:sha-<commit>`
   - `teleac/ubuntu20.04:latest`

## 在 TeleDesk 中引用

修改 `actele/TeleDesk` 的 `.github/workflows/build.yml`：

```yaml
image: teleac/ubuntu20.04:buildenv-cuda12.6.3-gcc10-cmake3.31.6-pipewire0.3.48-xmake3.1.1-rust1.95.0
```

镜像已经使用 `teledesk` 路径，不需要再保留 crossdesk 的兼容软链。

## 升级工具链

同时修改以下位置并保持一致：

1. `docker/linux-build/Dockerfile` 中 `CMAKE_VERSION`、`XMAKE_VERSION`、`RUST_VERSION`、`RUSTUP_VERSION` 的默认值。
2. `.github/workflows/build.yml` 中同名 env。
3. `STACK_TAG`，并把新 tag 同步到 TeleDesk 的 `build.yml`。

## 上游来源

Dockerfile 与校验脚本源自 `actele/TeleDesk`（`docker/linux-build/`），跟随 GPL-3.0-only 许可。
