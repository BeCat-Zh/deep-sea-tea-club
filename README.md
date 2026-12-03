# 深海茶会：异世界冒险娘团

**制作人：Brucie布鲁西**

《深海茶会》是六角色、四关的横版动作游戏。此仓库提供 MIT 开源占位版，内含几何角色、战斗、关卡、骨骼动画和 Web Audio 实时配乐。许可证与素材授权范围见 [LICENSE](LICENSE) 和 [ASSET-NOTICE.md](ASSET-NOTICE.md)。

## 游玩

[完整原画试玩](https://deep-sea-tea-club.bubblymirth128.chatgpt.site/) · [MIT 开源占位版](https://becat-zh.github.io/deep-sea-tea-club/mit.html)

双击 `mit.html` 可以离线试玩。开发时可以在当前目录运行 `python -m http.server 8000 --bind 127.0.0.1`，再打开 <http://127.0.0.1:8000/mit.html>。网页无需登录、安装依赖或构建。

| 操作 | 键盘 |
| --- | --- |
| 移动、跳跃 | A / D、空格 |
| 冲刺、下砸、普攻 | Shift、S、J |
| 切换近战和远程、释放技能 | R、Q / E |
| 使用药水 | 1 / 2 |
| 暂停、全屏、声音 | Esc、F、M |

手机可用屏幕按键。点击或按键后，浏览器才可能允许配乐播放。全屏受浏览器支持情况影响，游戏提供沉浸模式作为回退。

游戏将通关记录、选角、背包与音量记录在当前站点的浏览器存储中。切换站点域名、端口、浏览器或配置档后需使用该环境下的存档。网页没有账号系统，也没有上传存档的功能。

## 维护与部署

`mit.html` 包含全部 HTML、CSS 和 JavaScript。角色数据位于 `CREW`，骨点和动作位于 `BIND` 与 `CLIPS`，配乐位于 `LIBRETTO`。保留页面内现有制作人署名及许可声明。

GitHub Pages 使用 `main` 分支根目录和 `.nojekyll`，无需额外构建脚本。GitHub Pages 根目录的 `index.html` 跳转到独立托管的完整原画试玩。原画、衍生贴图、还原工具和包含原画的 HTML 在独立工作区维护。MIT 仓库的 `mit.html` 仅使用几何占位素材。
