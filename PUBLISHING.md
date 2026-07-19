# 发布仓库

可下载的压缩包有意排除了 `.git` 内部文件。每个子目录都具备完整、可独立发布的仓库结构。

对每个仓库执行以下命令：

```bash
cd autoguard-edge-capture
git init
git add .
git commit -m "初始化研究级 MVP"
git branch -M main
git remote add origin https://github.com/<account>/autoguard-edge-capture.git
git push -u origin main
```

对其他子目录重复上述操作。添加远程仓库之前，请先在 GitHub 上创建对应的空仓库。
