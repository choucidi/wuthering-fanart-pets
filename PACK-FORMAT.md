# 手机自制说明（弗糯糯 / 菲比啾比 桌宠）

本文件把做这两个包需要的全部信息集中在这里，可以在手机上照着做。
仓库：https://github.com/choucidi/wuthering-fanart-pets

---

## 0. 先看：现成可用的包

仓库根目录已经有两个能直接导入 DSH Go 的成品：

- `funuonuo-pet.zip` —— 弗糯糯
- `phoebe-pet.zip` —— 菲比啾比

手机浏览器直接下载：
- https://github.com/choucidi/wuthering-fanart-pets/raw/main/funuonuo-pet.zip
- https://github.com/choucidi/wuthering-fanart-pets/raw/main/phoebe-pet.zip

这两个包里的形象来自 Wiki 官方 Q 版立绘，动画各 10 组。
只有当你想要「换图 / 换动作」时才需要看下面。

---

## 1. 角色对应关系（别搞反）

| 包 id | 显示名 | 形象特征 | 素材文件 |
|---|---|---|---|
| `funuonuo` | 弗糯糯 | 薄荷绿长发、闭眼笑、红白蝴蝶结制服 | `assets/source/funuonuo-*.png` |
| `phoebe` | 菲比啾比 | 金发、白色宽檐帽、紫瞳、白蓝制服 | `assets/source/phoebe-*.png` |

已上传的源图（手机可直接存图）：
- 弗糯糯原图：https://github.com/choucidi/wuthering-fanart-pets/raw/main/assets/source/funuonuo-original.png
- 弗糯糯抠好透明底：https://github.com/choucidi/wuthering-fanart-pets/raw/main/assets/source/funuonuo-cutout.png
- 菲比啾比原图：https://github.com/choucidi/wuthering-fanart-pets/raw/main/assets/source/phoebe-original.png
- 菲比啾比抠好透明底：https://github.com/choucidi/wuthering-fanart-pets/raw/main/assets/source/phoebe-cutout.png
- 两角色预览图：https://github.com/choucidi/wuthering-fanart-pets/raw/main/assets/preview.png

---

## 2. zip 包的结构（必须严格一致）

zip **根目录**直接放 11 个文件，不要多一层文件夹：

```
pack.json
idle.png
happy.png
drag.png
walk.png
sleep.png
thinking.png
attention.png
notification.png
working.png
waking.png
```

只要根目录没有 `pack.json`，导入器就报「包内有文件不符合规范」。

---

## 3. 精灵表（每张 PNG）的硬性要求

| 项目 | 值 |
|---|---|
| 单帧尺寸 | 192 × 192 像素 |
| 帧数 | 30 帧/动画 |
| 排列方式 | **网格，21 列 × 2 行** |
| 整张 PNG 尺寸 | **4032 × 384**（21×192 宽，2×192 高） |
| 背景 | 完全透明（alpha=0） |
| 角色脚下基线 | 每帧内 y ≈ 180（画布 192 高） |

排列顺序：第 1 帧放左上角（0,0），第 2 帧放 (192,0)，…第 21 帧放 (3840,0)，
第 22 帧换行到 (0,192)，…第 30 帧放 (8×192, 192)。

**为什么必须 21 列**：单行 30 帧会得到 5760×192 的图，宽度超过 4096，安卓纹理上限撑不住，导入器直接判「不符合规范」。压到 4032 宽就过。

---

## 4. pack.json 的硬性校验（导入器逐条查）

1. `frameW == box.w × scale`，`frameH == box.h × scale`
   → 最省事的写法：`scale: 1`、`frameW: 192`、`frameH: 192`、`box: {"x":0,"y":0,"w":192,"h":192}`
2. `cols × frameW` 必须等于 PNG 实际宽度（21 × 192 = 4032）
3. `states` / `reactions` / `roam` 里引用的动画名必须都在 `animations` 里定义过
4. `sheet` 文件名不能带路径分隔符（只写 `idle.png`）
5. 每个动画还要带 `frames` 数组，30 项、下标从 0 开始，写法如：
   `"frames": [{"i":0,"ms":66.7},{"i":1,"ms":66.7}, … {"i":29,"ms":66.7}]`
   （模板里为了缩短省略了这一段，照抄时必须补上；`ms` 之和 ≈ 该动画的 `ms` 值）

---

## 5. pack.json 精简模板（改 id / name / sheet 即可）

```json
{
  "schema": 1,
  "id": "funuonuo",
  "name": "弗糯糯",
  "author": "choucidi",
  "license": "非商业同人，素材取自社交平台（B 站）公开二创短片",
  "source": "derived-fanart",
  "pixelArt": false,
  "scale": 1,
  "canvas": { "w": 192, "h": 192 },
  "anchor": { "x": 96, "baseline": 180 },
  "contentBox": { "x": 14, "y": 11, "w": 165, "h": 171 },
  "hitBoxes": {
    "default": { "x": 14, "y": 11, "w": 165, "h": 171 },
    "wide": { "x": 0, "y": 11, "w": 192, "h": 171 },
    "sleeping": { "x": 14, "y": 11, "w": 165, "h": 171 },
    "byAnim": {},
    "wideAnims": ["drag", "walk"],
    "sleepingAnims": ["sleep"]
  },
  "animations": {
    "idle":    { "sheet": "idle.png",    "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 2000 },
    "happy":   { "sheet": "happy.png",   "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 1400 },
    "drag":    { "sheet": "drag.png",    "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 1600 },
    "walk":    { "sheet": "walk.png",    "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 1200 },
    "sleep":   { "sheet": "sleep.png",   "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 3000 },
    "thinking":{ "sheet": "thinking.png","frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 2400 },
    "attention":{ "sheet": "attention.png","frameW": 192,"frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 900 },
    "notification":{ "sheet": "notification.png","frameW": 192,"frameH": 192,"cols": 21,"box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true, "ms": 800 },
    "working": { "sheet": "working.png", "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": true,  "ms": 1500 },
    "waking":  { "sheet": "waking.png",  "frameW": 192, "frameH": 192, "cols": 21, "box": { "x": 0, "y": 0, "w": 192, "h": 192 }, "loop": false, "ms": 900 }
  },
  "idlePool": { "everyMs": { "mean": 120000, "min": 45000, "max": 300000 }, "anims": ["happy", "thinking", "notification"] },
  "states": {
    "attention": ["attention"], "error": ["idle"], "idle": ["idle"],
    "notification": ["notification"], "sleeping": ["sleep"], "sweeping": ["walk"],
    "thinking": ["thinking"], "waking": ["waking"], "roam": ["walk", "idle"],
    "working": ["working"]
  },
  "bonus": {},
  "tiers": {},
  "timings": {},
  "reactions": { "drag": "drag", "tapLeft": "happy", "tapRight": "attention" },
  "roam": { "anim": "walk", "faces": "front" },
  "sleep": { "afterMs": 60000 }
}
```

菲比啾比那份只需改：`id` → `phoebe`、`name` → `菲比啾比`、`contentBox`/`hitBoxes` 的 x/y/w/h → `15,12,162,170`。

`states` 的每个值都是**数组**（按顺序尝试播放的动画名列表），写成字符串会解析失败；
`roam` 给多个动画时会轮换，例如 `["walk","idle"]`。

`contentBox` 是角色实际包围盒，用来定触摸区和气泡锚点；
算不准就写 `{"x":0,"y":0,"w":192,"h":192}`，能导入，只是点击判定会变成整格。

---

## 6. 每个动画的含义（决定了什么时候播）

| 动画 | 什么时候播 |
|---|---|
| `idle` | 默认待机 |
| `happy` | 被左键点一下、以及随机小动作 |
| `drag` | 被鼠标拎起来 |
| `attention` | 点右键、需要引起注意 |
| `notification` | 有新通知 |
| `walk` | 自己在桌面上溜达（roam）、清扫时 |
| `thinking` | 思考/等待回复 |
| `working` | 正在干活 |
| `sleep` | 60 秒没交互后睡觉 |
| `waking` | 刚被唤醒（只播一次） |

---

## 7. 手机上怎么替换形象

1. **拿源图**：上面第 1 节的 raw 链接直接存到相册（已经是透明底的那两张最省事）。
2. **换新图后要抠图**：iOS 相册里长按人物 → 「拷贝」→ 可得到透明 PNG；
   Android 可用「remove.bg」「PhotoRoom」等在线抠图。
3. **裁成 192×192 单帧**：任何能改画布的 App，把角色缩放到高度约 152~168 像素、居中偏下（底部留 12 像素空白），画布设 192×192。
4. **拼 21×2 网格**：需要能贴图定位的工具（如手机版 Photopea 网页、PicsArt 的拼贴自定义），
   画布建 4032×384，按第 3 节的坐标把同一张图复制 30 份（可以做位移/缩放/旋转做动画），导出 PNG。
   偷懒版本：30 帧全放同一张图也能导入，只是看起来不动。
5. **打包**：iOS 用「文件」App 新建文件夹，放入 pack.json 与 10 张 PNG，
   长按文件夹 → 压缩 → 得到 zip（注意 zip 里必须是这 11 个文件，不能再套一层）。
6. **上传**：GitHub 手机网页 → 仓库 → Add file → Upload files。
   或直接在自己手机上装 DSH Go 导入本地 zip，不必上仓库。

---

## 8. 已经踩过的坑（别再踩）

| 坑 | 现象 | 原因 |
|---|---|---|
| 单行精灵表 | 「包内有文件不符合规范，无法上传」 | PNG 宽 5760 > 4096 |
| box 不等于整帧 | 同上 | `frameW != box.w × scale` |
| zip 多套一层目录 | 同上 | 根目录找不到 pack.json |
| author 写错 | —— | 曾误写真实姓名，现统一为 `choucidi`，**不要再用任何真名** |
| 来源标注 | —— | 不要写具体 up 主与视频号，统一写「社交平台（B 站）公开二创短片」 |

---

## 9. 本地（这台电脑）已有的可复用资产

| 路径 | 内容 |
|---|---|
| `D:\dsh\lab\pet\pack3\` | 当前成品散装（两只 × 11 文件） |
| `D:\dsh\lab\pet\dist\*.zip` | 发布用 zip |
| `D:\dsh\lab\pet\build\cut2\` | 抠好的透明底立绘 |
| `D:\dsh\lab\pet\build\vframes\` | 从 B 站视频抠出的动作帧 |
| `D:\dsh\lab\pet\scripts\build_v3.py` | 生成 30 帧 × 10 动画精灵表的脚本 |
| `D:\dsh\lab\pet\scripts\pack_v3.py` | 打包成 zip 的脚本 |
| `D:\dsh\lab\pet\scripts\fetch_pics.py` | 从必应图片批量抓素材（需要本机代理 7890） |
