# Shuitun-Lulu-codex-pet (Lulu-capybara)

水豚噜噜（Lulu）是一个 Codex v2 动态桌面宠物：头顶小橙子、穿橙色短裤，待机时会抱着西瓜慢慢吃，并支持完整的任务状态动画和 16 个看向方向。

![噜噜吃西瓜待机动画](previews/idle.gif)

## 安装

```bash
git clone https://github.com/JMY2003/Shuitun-Lulu-codex-pet-Lulu-capybara.git
mkdir -p ~/.codex/pets/lulu-capybara
cp Shuitun-Lulu-codex-pet-Lulu-capybara/pet.json \
  Shuitun-Lulu-codex-pet-Lulu-capybara/spritesheet.png \
  ~/.codex/pets/lulu-capybara/
```

安装后重启 Codex，或在宠物选择器中重新选择“水豚噜噜”。

## 动作与触发

| 状态 | 动作 | 常见触发场景 |
| --- | --- | --- |
| `idle` | 抱起西瓜、咬一口、咀嚼并满足地微笑 | 无任务活动时待机 |
| `running-right` | 向右奔跑 | 向右拖动宠物 |
| `running-left` | 向左奔跑 | 向左拖动宠物 |
| `waving` | 挥手 | 打招呼或吸引注意 |
| `jumping` | 跳起 | 悬停或俏皮互动 |
| `failed` | 向后躺倒 | 任务失败、取消或受阻 |
| `waiting` | 期待地请求确认 | 等待批准、帮助或用户输入 |
| `running` | 使用小笔记本敲代码 | Codex 正在执行任务 |
| `review` | 点头检查结果 | 输出完成、等待审阅 |
| `look-*` | 朝 16 个方向转头和注视 | 指针离开中心死区时 |

## 技术规格

- Codex pet `spriteVersionNumber`: `2`
- 图集：`1536 × 2288` PNG，透明背景
- 布局：`8 × 11`，单元格 `192 × 208`
- 标准动画：9 行
- 看向方向：16 个，每 `22.5°` 一个方向
- 最小实际可见安全留白：`33px`

## 文件

- `pet.json`：宠物清单
- `spritesheet.png`：可直接安装的 v2 动画图集
- `previews/`：9 个标准状态的 GIF 预览
- `assets/contact-sheet.png`：完整 11 行动作检查表
- `assets/look-directions.png`：16 个看向方向检查表
- `qa/`：图集、方向与边缘安全验证结果

![完整动作检查表](assets/contact-sheet.png)

![16 个看向方向](assets/look-directions.png)
