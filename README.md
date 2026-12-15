# Kemo3D — Tauri v2 便携版工程

## 云端一键编译便携版 `Kemo3D.exe`（推荐）
1. 在 GitHub 新建一个仓库（公开或私有均可）。
2. 将本压缩包解压后的全部文件（务必包含 `.github` 文件夹）上传到仓库根目录。
3. 打开仓库顶部的 **Actions** 页面，等待约 3~5 分钟编译完成。
4. 点击完成的构建记录，在底部 **Artifacts** 下载 `Kemo3D-Portable-Windows-x64`，解压即可得到带 Kemo 图标的绿色单文件 `Kemo3D.exe`（体积约 6~10MB，双击即用）。

## 本地编译（如已安装 Rust + MSVC + Node.js）
```bash
npx @tauri-apps/cli@2 build --no-bundle
```
编译产物位于：`src-tauri/target/release/kemo3d.exe`
