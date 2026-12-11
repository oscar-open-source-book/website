# 「OSCAR·开源之书·共读」上海站 · 2026-12-19 海报提示词（v2 · 议程更新后）

> 更新日期：2026-11-30 ／ 目标模型：**ChatGPT Image 2**（或同等文生图）
> v1 见 `poster-prompt-2026-12-19-shanghai.md`（11-11，议程尚有「征集中」空档）
> 活动页：https://osbook.opensourceway.blog/events/2026-12-19-shanghai-reading-meetup/
> 报名页：https://osbook.opensourceway.blog/signup/2026-12-19/
> 二维码：`https://osbook.opensourceway.blog/images/events/2026-12-19-signup-qr.png`
> （882×882，41 模块，ERROR_CORRECT_H，border=4 静区 — 已生成）

---

## 一、这次活动的全部确定信息（海报文案的唯一来源）

| 项 | 内容 |
|---|---|
| **品牌** | 「OSCAR·开源之书·共读」 |
| **场次** | 上海站 · 华东师范大学普陀校区 · 计算机楼 2 楼会议室 |
| **时间** | 2026.12.19（周六）· 13:30 签到 · 14:00 开始 |
| **地点** | 华东师范大学普陀校区 · 计算机楼 2 楼会议室（场地由王伟提供） |
| **分享人** | 甘莅豪、赵云虎、**李大维**、王伟、庄表伟、适兕 |
| **辩论** | ⚔️ battle：庄表伟 vs 适兕 |
| **策划** | 王厚　**策展**：适兕 |
| **咖啡 / 小食** | 王厚 / 振华 |
| **署名** | 开源之道 · 适兕 × 窄廊 |

### 两本书（本场独有的结构）

- **《Peer Production: How Group Cooperation Shapes Our World》** — Hill / Pentzold / Shaw，MIT Press 2026
- **《超级趋势：机器工作，人类生活》** — 拉斯·特维德（Lars Tvede），中信 2026

### 议程（定稿，不再是「草案」）

```
13:30  签到 · 自由交流
14:00  甘莅豪：《Peer Production》阅读分析
15:00  茶歇
15:15  赵云虎：《超级趋势：机器工作，人类生活》
15:45  李大维：开源捡漏 —— 被停服的硬件，能不能靠开源捡回来
16:30  辩论 battle：庄表伟 vs 适兕
17:15  现场讨论 · 合影
```

---

## 二、v2 的设计判断：议程已经满了，视觉该换

v1 的核心视觉是「两张相对的椅子，一张空着」——那张空椅子对应的是**还在征集中的时段**。

现在时段满了。**空椅子这个隐喻的前提消失了。**

而新加入的这场分享，恰好给了一个更好的东西。

### 李大维的题目是一份材料，不是一个观点

> 被搜狗停止服务的 E1 智能录音笔 —— 设备没坏，是云端服务没了。

这件事的质感是**具体的、有摩擦的**：一个量产的工业产品，因为厂商关掉服务器变成电子垃圾，然后被人用开源重新接回来。

这和前两场完全不同：

- 《Peer Production》问的是**人为什么能协作**（理论）
- 《超级趋势》问的是**机器接手之后人剩下什么**（趋势）
- 李大维讲的是**一件已经发生的、可以拿在手上的事**（实物）

三个层次：理论 → 趋势 → 实物。海报应该抓最下面那层，因为它是唯一能画出来的。

### 主视觉：一台被重新接通的旧设备

```
一张旧木桌上，放着一台小型的旧电子设备（录音笔形态，磨砂黑/银灰塑料外壳，
边角有使用痕迹）。设备侧面插着一根手工焊接的线，线头裸露、焊点可见，
连向画外。设备上有一颗小小的指示灯，亮着微弱的暖橙色光。
```

**为什么是这个**：

- 「插着线」「焊点裸露」是不体面的、真实的——正是拾回的样子
- 那颗亮着的灯是全部意义所在：**它本来死了，现在活着**
- 不画电路板、不画二进制、不画机器人——只有一件旧物和一根线

**不要画成「新设备」**。必须是旧的、有磨损的、不值钱的。这台东西的价值不在它本身，而在于「有人愿意把它接回来」。

### 备选 B：桌上三样东西

一张旧木桌，从左到右摆三件物：一本摊开的书、一台合着的笔记本电脑、一台插着线亮着灯的旧设备。

—— 直接对应三场分享的三种材料（理论 / 趋势 / 实物）。风险是像「展台」，静态、没有故事。

### 备选 C：仍然用 v1 的两张椅子

如果觉得换视觉成本太高，v1 的方案 A 仍然可用，**只需把空椅子的含义从「征集中」改成「留给现场的人」**。

但我不推荐——那个隐喻是给「待定」设计的，现在议程满了，留着会显得没更新。

**推荐 A（旧设备 + 一根线）**：它是这一场唯一一个能让人「看见」的东西，而且不需要画人脸。

---

## 三、主推提示词（方案 A · 旧设备与一根线）

```
Create a vertical event poster, 3:4 aspect ratio, print quality.

=== VISUAL ===
A single small, old portable audio recorder resting on an aged wooden table,
photographed in warm late-afternoon side light. The device is matte dark grey
polycarbonate with worn edges, faint scratches, a slightly yellowed rubber
side panel — the surface of something used for years and no longer
manufactured. On its top face one tiny LED indicator glows a soft warm amber.

From the device's side port emerges a thin hand-soldered cable: the insulation
stripped back, the solder joints exposed and slightly uneven, the wire leading
out of the frame. It is obviously a repair, not a product design.

Behind the device, out of focus: a quiet university seminar room, a softly
blurred window, a hint of green plant. Dust motes drift in the angled light.
There is nothing else on the table.

The device sits in the upper 45% of the frame. Below it the wooden table
falls into calm, deep, even shadow — a clean quiet zone where typography
sits. Keep that lower area empty: no objects, no grain clutter, no decoration.

Mood: something was dead and has been brought back. Quiet satisfaction, not
triumph. Slightly improvised, honest, unglamorous. No people, no hands, no
faces. The point is the small light that is on.

Palette: warm off-white #F5F0E8, aged wood brown, one amber accent from the
LED, deep near-black shadow, subtle deep Prussian blue #1B3B6B in the cool
shadows, antique bronze #B4A078 for small typographic accents.

Style: photorealistic editorial photography, medium format, 50mm lens at f/2.8,
natural light only, shallow depth of field, fine film grain. No glossy
post-processing. No product-render lighting.

=== TYPOGRAPHY (render exactly, Simplified Chinese) ===
Render all text below in correct Simplified Chinese. Use a refined Chinese
serif typeface (Source Han Serif / Noto Serif CJK style). Clean kerning,
generous line height, left-aligned in the lower half.

Top edge, small, wide letter-spacing, antique bronze #B4A078:
  OSCAR · 开源之书 · 共读 · 上海站

Main title, largest, deep ink #2C2A26:
  还能救回来的东西

Subtitle line, same size, slightly smaller:
  就不算死

Subtitle, medium, muted gray #6B6B6B:
  两本书 · 一场辩论 · 一件被开源救活的旧设备

Details, small, dark gray:
  2026.12.19 周六 · 13:30 签到 · 14:00 开始
  华东师范大学普陀校区

Speakers line, small, dark gray:
  分享：甘莅豪 · 赵云虎 · 李大维 · 王伟 · 庄表伟 · 适兕

Debate line, small, antique bronze #B4A078:
  辩论 battle：庄表伟 vs 适兕

Bottom left, small, antique bronze #B4A078:
  开源之道 · 适兕 × 窄廊

Bottom edge, smallest, gray:
  策划：王厚 · 策展：适兕

Bottom right: leave a clean empty square (about one sixth of the poster width)
framed by a thin light line, no content inside — a QR code goes there later.

=== CONSTRAINTS ===
Correct Simplified Chinese characters are mandatory: no garbled glyphs, no
invented characters, no pseudo-Chinese strokes. Punctuation must be full-width
Chinese where used. No English except "OSCAR" and "battle". No watermark,
no signature scribbles.

NEGATIVE: no gibberish characters, no broken glyphs, no Latin filler text,
no circuit boards, no binary code, no glowing blue tech effects, no robots,
no androids, no humanoid machines, no screens showing code, no gears,
no lightbulb, no globe, no handshake, no graduation caps, no cartoon style,
no brand logos on the device, no visible brand names, no price tags,
no people, no faces, no hands, no arms.
```

### 若模型把标题渲染错了，改用这个降级版

主标题砍成单行：

```
Main title, largest, deep ink #2C2A26:
  还能救回来
```

副标题改为 `两本书 · 一场辩论 · 一件旧设备`。

---

## 四、备选 B · 桌上三样东西（提示词）

把 VISUAL 段替换为：

```
A single aged wooden table photographed from a low three-quarter angle in warm
late-afternoon light. Three objects sit in a loose row across the table, spaced
with deliberate gap:

left — a thick hardcover book lying open, pages catching the light;
middle — a closed matte laptop;
right — a small old portable audio recorder with worn edges, a thin
hand-soldered cable emerging from its side port, and one tiny amber LED lit.

Nothing else on the table. A quiet seminar room blurs behind. Angled light from
the left rakes across the wood grain. Dust motes in the air.

The objects occupy the upper 45% of the poster. Below, the table falls into
calm deep shadow — a clean quiet zone for typography. No objects there.

Mood: three kinds of material, one conversation — a theory, a trend, a physical
thing that was brought back to life. Restrained, honest, no drama.
No people, no hands, no faces.
```

TYPOGRAPHY / CONSTRAINTS 段与方案 A 相同，仅把 NEGATIVE 里的
`no brand logos on the device` 换成 `no product-catalog arrangement, no price tags`。

---

## 五、出图后必做的核对

AI 生成中文一定会出错，这不是「可能」，是「一定」。**逐字核**：

| 必核项 | 检查方法 |
|---|---|
| **「适兕」的「兕」** | 最常见的错字：会写成「适咒」「遏兕」「适兄」。放大到 200% 逐笔看 |
| **「莅」** | 甘莅豪的「莅」，易错成「笠」「位」 |
| **「赵」云虎** | 姓氏不能错 |
| **「庄」表伟** | 不能写成「庄表委」 |
| **「李大维」** | 本场新增，模型没见过这个名字，最容易出错 |
| **日期** | 必须是 **2026.12.19 周六** —— 12 月 19 日确实是周六 |
| **场地** | 「普陀校区」四个字必须齐全 |
| **「辩论 battle」** | battle 是本场唯一允许出现的英文 |
| **设备不能有品牌名** | 如果画出「搜狗」「Sogou」等字样，重出——这台设备代表的是「所有被停服的东西」，不是某一个品牌 |
| **二维码位** | 必须是**纯色空白方块**，里面不能有任何 AI 画的图案 |

### 二维码必须后期贴，禁止 AI 画

AI 画的二维码**结构不合法，永远扫不出来**。提示词里让它留一个空白方块，
出图后用脚本把真码融进去：

```bash
cd ~/developing/oscar-website
python3 scripts/poster-qr.py <海报图.png> "https://osbook.opensourceway.blog/signup/2026-12-19/" \
  --size 320 --margin 60
```

贴完**必须实扫验证**：手机相机对准 → 应打开报名页 → 标题显示
「报名 · 「OSCAR·开源之书·共读」上海站 2026-12-19」。

---

## 六、提示词禁忌清单（每次都在踩的坑）

| 别做 | 为什么 |
|---|---|
| 让 AI 画二维码 | 结构不合法，永远扫不出 |
| 出现人脸/手 | 一画脸，整张图的「安静感」立刻崩塌 |
| 加「科技感」蓝光、电路板、二进制 | 和「读书会」气质冲突，且是 AI 廉价感的重灾区 |
| 画机器人/仿生人 | 这一场谈的是「人的位置」，画机器人就把问题窄化成科幻 |
| 把旧设备画成新产品 | 价值在于「旧」和「被救回来」，画成新机就失去全部意义 |
| 设备带上品牌名 | 它代表「所有被停服的东西」，不替任何厂商代言 |
| 写大段议程 | 海报是吸引人停下，不是日程表；议程留给活动页 |
| 用「教授」等头衔 | 「开源之道」的主张：title 留在读书会门外 |
| 让 AI 自由发挥文案 | 所有中文必须逐字给定，不给它创作空间 |
| 一次不满意就重写整个提示词 | 只改出错的那一段（先看是不是 VISUAL 段的问题） |

---

## 七、可直接复制的成图参数

- **比例**：3:4 竖版（1024×1365 或 1536×2048）
- **风格**：photorealistic editorial photography（不要 illustration / 3D render）
- **中文**：Source Han Serif / Noto Serif CJK 观感
- **主色**：暖白 `#F5F0E8` + 深墨 `#2C2A26` + 古铜 `#B4A078` + 普鲁士蓝 `#1B3B6B`
- **光**：傍晚侧光，暖，单一光源
- **留白**：下半部至少 40% 是干净区域，给文字和二维码
