# Q 版初音未来 · Miku Q

会眨眼、挥手和小跳的 Q 版初音未来。她扎着青绿双马尾，戴着粉黑耳机，是一只可以在 Codex 桌面端使用的自定义宠物。

动画采用 v2 格式，包含 **73 帧、9 种动画状态和 16 个注视方向**。

## 下载

[下载 ZIP](https://github.com/15671553190/miku-q/archive/refs/heads/main.zip)

- [`pet.json`](./pet.json) 保存宠物的名称、ID 和图集路径。
- [`spritesheet.webp`](./spritesheet.webp) 是透明背景的完整动画图集。

<details>
<summary>查看动画图集</summary>

![Q 版初音未来的动画帧图集](./spritesheet.webp)

</details>

## 在 Windows 上安装

1. 下载并解压 ZIP。
2. 在文件资源管理器打开 `%USERPROFILE%\.codex\pets`，新建 `miku-q` 文件夹。若你设置了 `CODEX_HOME`，就在它的 `pets` 目录下创建。 [官方文件结构](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/SKILL.md#standard-workflow)
3. 把 `pet.json` 和 `spritesheet.webp` 复制进 `miku-q`，保持文件名原样。
4. 打开客户端的 **设置 → 宠物**，点击 **刷新**，选择 **Q版初音未来**。在聊天框输入 `/pet`，她就会出现在桌面上。 [官方宠物指南](https://learn.chatgpt.com/docs/pets?surface=app)
