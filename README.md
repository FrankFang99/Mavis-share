# Mavis Session Share

PC 端 ↔ 移动端 session 同步工具(个人自用版)

## 这是什么

让 Mavis 在 PC 端分享的 session 可以在手机浏览器上查看和轻量编辑。

## 当前状态

- ✅ H5 前端:已完成,部署在 GitHub Pages
- ⚠️ Python 后端:已完成但**未部署到公网**(本仓库不含)
- ✅ 演示模式:打开页面就是 demo,可以体验完整交互

## 怎么用(现在)

打开 https://FrankFang99.github.io/Mavis-share 看到的就是 H5 页面,默认是 demo 数据。

### 在 PC 端分享一个 session(目前需要本地跑后端)

```bash
# 1. 启动后端
cd /workspace/share
python3 server.py  # 监听 8765 端口

# 2. 让 Mavis 分享(在 PC 端对话里说"共享这个 session")
# Mavis 会调 cli.py 生成 token + 链接 + 二维码

# 3. 把链接发到手机,或者扫码
```

## 架构(简洁版)

```
PC 端 Mavis
  ↓ cli.py(分享)
  ↓
云端存储 /workspace/share/sessions/<id>/
  ↓
HTTP 后端 server.py(端口 8765)
  ↓
H5 页面(本仓库,部署在 GitHub Pages)
  ↓
手机浏览器
```

## 文件结构

- `index.html` — H5 移动页面(唯一对外的资产,部署在 GitHub Pages)
- `README.md` — 本文件
- `../share/` — Python 后端代码(server.py / share.py / cli.py)

## 已知限制

- GitHub Pages 只能托管静态文件,Python 后端不在本仓库
- 当前 H5 用 localStorage 模拟后端,真分享需要本地或云端跑后端
- 手机端"已读"不回传给 PC(节省流量,简化状态)

## 后续

- 部署 Python 后端到 Render / Fly.io / Cloudflare Workers
- 接入 MiniMax 原生移动 App 的"跨端会话"入口
- 支持更多内容类型(语音、视频)
