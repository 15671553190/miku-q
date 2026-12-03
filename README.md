# Q 版初音未来 · Miku Q

会眨眼、挥手和小跳的 Q 版初音未来。她扎着青绿双马尾，戴着粉黑耳机，可以作为自定义宠物悬浮在桌面上。

## 动画预览

![Q 版初音未来的九种动画状态](./preview/miku-q.gif)

桌面宠物采用 v2 格式，共 **73 帧、9 种动画状态和 16 个注视方向**。

<details>
<summary>查看原始动画图集</summary>

![透明背景的 Q 版初音未来动画图集](./spritesheet.webp)

</details>

## 下载与安装（Windows）

1. [下载并解压 ZIP](https://github.com/15671553190/miku-q/archive/refs/heads/main.zip)。
2. 在文件资源管理器打开 `%USERPROFILE%\.codex\pets`，新建 `miku-q` 文件夹。若你设置了 `CODEX_HOME`，就在其 `pets` 目录下新建。 [官方文件结构](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/SKILL.md)
3. 把 [`pet.json`](./pet.json) 和 [`spritesheet.webp`](./spritesheet.webp) 复制进同一个 `miku-q` 文件夹，保留文件名。
4. 打开桌面客户端的 **设置 → 宠物**，点击 **刷新**，选择 **Q版初音未来**。在聊天框输入 `/pet`，显示桌面浮窗。 [官方宠物指南](https://learn.chatgpt.com/docs/pets?surface=app)

## 动作怎么触发

| 想看什么 | 在 Windows 桌面客户端怎么触发 |
| --- | --- |
| 眨眼、发尾轻摆 | 保持待机，动作会自动循环。 |
| 小跳、双马尾回弹 | 把鼠标移到她身上。想再跳一次，先移开再移回来。 |
| 向左跑、向右跑 | 按住她的身体，往相应的方向拖动。 |
| 挥手 | 客户端首次唤出这只宠物时播放欢迎动作。 |
| 工作、等待、待查看、失败 | 随任务状态自动切换。 |
| 16 向注视 | 客户端可根据电脑操作的虚拟光标或快捷聊天的输入光标切换方向。 |

任务状态与拖动操作见 [官方宠物指南](https://learn.chatgpt.com/docs/pets?surface=app)。Windows 上的鼠标与注视表现见 [Codex 讨论](https://github.com/openai/codex/issues/33224)。

## ChatGPT Dot

ChatGPT Dot 的名称和外观在 Dot 设置中管理。上面的安装步骤和动作表适用于 Codex 桌面宠物。 [Dot 官方指南](https://learn.chatgpt.com/docs/dots/getting-started)
