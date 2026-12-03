# NodeSeek Pro Max

**让 NodeSeek / DeepFlood 刷帖更省事的油猴脚本**：不用翻页、自动签到、一键回复、屏蔽不想看的内容，还能看到对方被管理员处理过的记录。

**[👉 一键安装](https://raw.githubusercontent.com/RocAtlas/nodeseek-pro-max/main/NodeSeek-Pro-Max.user.js)** · [Greasy Fork](https://greasyfork.org/scripts/605053) · [问题反馈](https://github.com/RocAtlas/nodeseek-pro-max/issues)

---

## 你可能正需要的

| 日常 | 脚本怎么解决 |
|---|---|
| 翻页太麻烦，看完一页还要点下一页 | **自动加载下一页**：帖子列表和评论区往下滑就自动接上 |
| 每天忘记签到，鸡腿白白少拿 | **自动签到**：打开论坛就自动签到 |
| 回复总是那几句，每次都要重新打字 | **快捷回复**：常用回复存起来一键发送，「赞一个」「同问」直接点 |
| 交易前不知道对方靠不靠谱 | **用户名片卡**：悬停看资料和安全评分，还能查到他被**扣鸡腿、禁言、移版**的历史记录 |
| 广告帖、水帖、某些人的发言不想看 | **关键字屏蔽 + 黑名单**：按关键字、用户等级、指定用户屏蔽 |
| 楼中楼回复乱成一团，看不出谁在回谁 | **评论树**：回复按树状排列，对话关系一目了然 |

> 所有功能都能在设置面板里单独开关，用不上的关掉就行。
---
** 功能展示（pc/mobile 双端兼容）： **
- 腳本設置 按鈕
![gAwuokE2ZK8jAWDK0M4c4hE8MnOJZnY7](https://cdn.nodeimage.com/i/gAwuokE2ZK8jAWDK0M4c4hE8MnOJZnY7.png)
- 基礎功能展示
![W1NgJLdKmUBfqtBVHdhSEpPXtTKLKUbI](https://cdn.nodeimage.com/i/W1NgJLdKmUBfqtBVHdhSEpPXtTKLKUbI.png)
- 評論樹
![XtOVsIg5aoUHXCtdf5IqvuktpiOiUIv6](https://cdn.nodeimage.com/i/XtOVsIg5aoUHXCtdf5IqvuktpiOiUIv6.png)
![8cDdXVq2VHsGRl0CIiXYZft4NSZ0GdGr](https://cdn.nodeimage.com/i/8cDdXVq2VHsGRl0CIiXYZft4NSZ0GdGr.png)
- 違規記錄
![tvQrR4lHaWTxasvgbsMZDH8aYBy6KuNG](https://cdn.nodeimage.com/i/tvQrR4lHaWTxasvgbsMZDH8aYBy6KuNG.png)
- 名片風格切換
![UtYpJEx3PINNnPuzYbIywuYuOidqXRsI](https://cdn.nodeimage.com/i/UtYpJEx3PINNnPuzYbIywuYuOidqXRsI.png)
---
## 安装（1 分钟）

1. 安装脚本管理器：[Tampermonkey](https://www.tampermonkey.net/)（推荐）或 [Violentmonkey](https://violentmonkey.github.io/)；iPhone / iPad 用 [Userscripts](https://apps.apple.com/app/userscripts/id1463298887)
2. 点击 **[一键安装](https://raw.githubusercontent.com/RocAtlas/nodeseek-pro-max/main/NodeSeek-Pro-Max.user.js)**，在弹出的页面点「安装」
3. 打开 NodeSeek，点页面顶部的脚本图标进入「脚本设置」，按需开关功能

> 如果装过原版 NodeSeek Pro+，请先停用原版，避免功能冲突。

## 全部功能

<details>
<summary><b>浏览</b>：自动翻页、评论树、帖子预览、浏览历史……</summary>

- 自动加载下一页（帖子列表 / 评论区可分别开关）
- 评论树：楼中楼按树状展示，可一次加载后续多页评论
- 列表帖子预览：不用点进去就能看内容
- 鼠标悬停预加载：打开帖子更快
- 新标签页打开帖子
- 自动跳转外部链接（跳过中转页）
- 浏览历史记录（可设保存天数和上限）
- 已访问帖子变色（浅色 / 深色模式分别设置颜色）
- 网页平滑滚动、时间中文化
</details>

<details>
<summary><b>回复</b>：快捷回复、楼层快捷回复、私信按钮……</summary>

- 快捷评论：自定义常用回复，支持分组管理
- 快捷键快捷回复
- 楼层快捷回复：赞一个、赞同、同问、收藏
- 回复后停留在原楼层，不跳走
- 详情页私信快捷按钮
</details>

<details>
<summary><b>用户</b>：名片卡、安全评分、管理记录、好友高亮……</summary>

- 用户名片卡：帖子页、列表页都能显示，可调风格、磨砂强度、弹出方式
- 用户资料与安全评分
- 历史管理记录：加减鸡腿、禁言、移版、锁帖、设为推荐阅读等
- 本地好友高亮：好友的帖子和评论用指定颜色标出
</details>

<details>
<summary><b>过滤</b>：关键字、低等级、黑名单……</summary>

- 关键字屏蔽与高亮
- 低等级内容屏蔽
- 高级黑名单：可分别作用于楼主、评论、列表作者，支持多种显示模式
</details>

<details>
<summary><b>阅读与其他</b>：代码高亮、图片预览、图床上传、签到……</summary>

- 自动签到（可选签到方式）和签到提示
- Callout 语法支持（渲染 `> [!NOTE]` 等提示块）
- 代码高亮
- 图片沉浸预览
- 深色模式皮肤同步
- 图床上传助手
- 侧边卡片通知增强
- 邮箱入口
- 设置备份与恢复
</details>

## 常见问题
**脚本没有生效？**
确认脚本管理器里本脚本已启用，然后刷新页面。

---

### *功能使用說明：*
* ### 帖子预览、玻璃名片、快捷回复、自动签到等基础功能 說明：https://www.nodeseek.com/post-1048631-1
* ### 移动端功能介绍查看该贴 說明：https://www.nodeseek.com/post-1057013-1
* ### 评论后自动停留原楼层功能 說明：https://www.nodeseek.com/post-1057086-1
* ### 评分系统功能 說明：https://www.nodeseek.com/post-1063091-1
* ### 评论树功能 說明：https://www.nodeseek.com/post-1065706-1 
* ### 「预显示」功能+省流功能 說明：https://www.nodeseek.com/post-1078833-1
* ### 「iOS 27 液态玻璃」名片风格 說明：https://www.nodeseek.com/post-1091514-1
* ### 「脚本设置」功能 說明: https://www.nodeseek.com/post-1085866-1

---

## 更新日志

**v1.5.47**
- 查询会话过期时自动重新获取；查询失败时输出调试日志

## 说明与致谢

- 本项目基于 [NodeSeek Pro+](https://greasyfork.org/scripts/602733) 修改，感谢原作者的开源贡献。
- 管理记录数据来自 [NodeSeek 管理记录查询](https://nodeseek-rulings.898252.xyz/)，只查询论坛公开的管理记录，结果缓存 5 分钟以减少请求。
- 以 [GPL-3.0](LICENSE) 许可证发布。
