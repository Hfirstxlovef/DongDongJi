# 咚咚鸡 · 安装包发布

本仓库仅用于发布**咚咚鸡（DongDongJi）官方安装包**，不包含产品源码。

## 下载

- 前往 [Releases](https://github.com/Hfirstxlovef/DongDongJi-Releases/releases) 选择版本和对应平台。
- 官方下载页：<https://dongdongji.chaitin.cn/download/>
- Release 附件提供 macOS（Apple Silicon / Intel）、Windows x64 与 Linux x86_64 安装包。

## 校验

每个版本的 Release 说明列有文件名、大小与 SHA-256。下载后请核对：

```sh
shasum -a 256 <安装包文件名>
```

Windows PowerShell：

```powershell
Get-FileHash <安装包文件名> -Algorithm SHA256
```

> 本仓库只托管安装包，不上传源代码、构建脚本或配置。GitHub 自动生成的源码压缩包仅包含本说明文件。
