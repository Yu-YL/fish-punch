# 🐟 小鱼出气筒 Cute Fish Punch

一个完全在浏览器运行的摄像头手势小游戏：对着镜头快速挥拳/拍击小鱼，击中 10 条后出现「消气了吗宝 🥺」。

## 功能
- MediaPipe Hand Landmarker：浏览器本地双手追踪
- 快速挥拳 + 握拳组合判定，降低误触
- 可爱小鱼随机游动、击飞、粒子反馈
- Web Audio API 即时生成「啵」音效，无版权音乐文件依赖
- 手机 / 电脑响应式界面
- 摄像头帧不上传服务器

## 本地运行
摄像头 API 需要安全上下文。不要直接双击 `index.html`，在项目目录运行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## GitHub Pages
1. 新建 GitHub repository，把本项目全部文件上传。
2. Repository → Settings → Pages。
3. Build and deployment 选择 `Deploy from a branch`。
4. Branch 选择 `main` 和 `/ (root)`，保存。
5. 等待 GitHub Pages 部署完成后打开 HTTPS 地址，并允许摄像头权限。

## 关于音乐/音效
当前版本使用 Web Audio API 实时生成命中音效，因此仓库不需要附带第三方音频文件，也没有音乐版权问题。若要加入 BGM，可把你拥有使用权的 `bgm.mp3` 放到 `assets/`，再用 `<audio>` 播放。

## 调参
`game.js`：
- `TARGET=10`：每轮目标数
- `FISH_COUNT=7`：同时出现的小鱼数
- `speed>16`：挥击速度阈值；降低会更容易触发
- `f.r+45`：命中判定范围

> 安全提示：游戏识别镜头中的挥击动作，不需要也不建议真的击打屏幕、设备或其他物体。
