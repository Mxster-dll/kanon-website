# Kanon Website

Kanon 多模型工作台官网。此仓库仅包含公开的网站静态文件。

- 官网部署目标为 GitHub Pages。
- Windows 和 Android 安装包仍由私有的 `Mxster-dll/Kanon` 仓库提供，下载链接需要访问权限。
- 所有修改发布到 `main` 分支后，由 GitHub Actions 自动部署。

## Preview locally

```powershell
python -m http.server 4173 --directory site
```
