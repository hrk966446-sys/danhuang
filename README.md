# 拾光小锁 · 像素贪吃蛇

单文件网页像素贪吃蛇，支持五关 + 隐藏关卡 + 无限模式。

## 在线试玩（GitHub Pages）
打开仓库的 Settings → Pages，Source 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后等待 1~2 分钟，访问：

`https://<你的用户名>.github.io/<仓库名>/`

## 本地运行
直接双击 `index.html` 即可（音频、图片都在 `assets/` 下，保持目录结构不要拆开）。

## 目录
- `index.html` 游戏本体（内联 CSS/JS，无构建依赖）
- `assets/hero/` 五关 + 无限模式蛇头四向 sprite
- `assets/items/` 16 种收集目标素材
- `assets/block/` 固定 / 移动障碍素材
- `assets/audio/` 两首 BGM + 两个音效
