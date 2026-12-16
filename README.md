# FitForge · 把一周的动作做成训练卡

家里只有一对哑铃，不知道怎么排一周？选一个现成模板，换掉做不了的动作，把每天的组次和演示导出到手机。**离线可用，不用注册。**

[下载完整项目](https://github.com/soberbw-hash/FitForge/archive/refs/heads/main.zip) · [看动作库](#screens) · [数据与许可](#data)

下载后先解压，双击 **`fitforge.html`**。把旁边的 `gifs/` 一起保留，否则部分动作只能看到静态图。`index.html` 是开发模板，不是离线成品。

## 1. 先选一天练什么

在「周计划」打开模板库，从 18 套模板里挑一套，或按自己的节奏手动排。下面用「一对哑铃全身」举例。

![模板库按训练目的展示训练天数和适用器械](docs/readme/choose-plan.jpg)

载入模板后，点某天的动作就能改组数、次数和重量。重量留空按自重处理，不计入负重容量。

![周一至周日的哑铃周计划，休息日与训练日并列](docs/readme/dumbbell-week.jpg)

<a id="screens"></a>

## 2. 没有对应器械？换动作

| 知道动作名 | 只知道想练哪个部位 |
| --- | --- |
| ![动作库卡片与搜索筛选](docs/screenshot-library.png) | ![胸肌高亮及右侧可选动作列表](docs/screenshot-musclemap.png) |
| 在动作库搜索中文名或别名，再按固定器械、自由器械、自重筛选。点详情看分步要领和协同肌。 | 在肌肉地图上点选正面或背面的肌群，从关联动作中挑合适的替代项。 |

选好后点动作卡的 **＋**，指定训练日。项目内含 **1,324 个动作演示**，能直接看动作，不必切出去搜视频。

## 3. 跟着练，或导成卡片带走

- **电脑旁跟练**：在有安排的训练日按 `S`，动作循环播放；每完成一组打勾，进入组间休息倒计时。中断后可以继续。
- **发到手机**：点「导出训练卡」，选当天或全部训练日。用 PNG 对照组次，用 GIF 看动作。导出图片不会同步修改周计划。
- **需要计算**：从「工具箱」查杠铃片配重、训练容量、1RM、BMI、热量和心率区间估算；结果不是个性化训练处方。

![导出窗口里可以先看卡片，再确定要带走的训练日和图片格式](docs/screenshot-export.png)

<details>
<summary>展开看一张会动的训练卡</summary>

<img src="docs_demo.gif" width="440" alt="动作动图和当日组次排在一张训练卡里">

</details>

### 计划保存在哪里？

周计划、临时跟练进度和主题存在当前浏览器。换设备、清除站点数据或退出无痕窗口后可能丢失。这里没有账号同步，也不长期记录训练成绩。想保留某版计划，先导出图片。

快捷键：`1` 至 `4` 切换动作库、周计划、肌肉地图、工具箱；`/` 搜索；`?` 看帮助；`Esc` 逐层关闭弹窗。

<details>
<summary>从源码构建与检查</summary>

需要 Node.js 18+。仓库已带动画帧数据，通常只需：

```bash
node _verify_categories.js
node build_html.js
```

改了数据时先运行 `node build_data.js`、`node build_extra.js`；要重建热度表再运行 `node build_popularity.js`。只有重新提取动画帧才需要 Python 3、Pillow 和 `python build_anim.py`。

- [动作浏览与排期](app.js) · [模板](templates.js) · [跟练](session.js) · [工具箱](power.js) · [卡片导出](export_card.js)
- [构建脚本](build_html.js) 输出桌面入口 `fitforge.html` 及网页入口 `web/index.html`、`web/anim/`。发布网页版时还要把 [gifs/](gifs/) 放到 `web/gifs/`；只发 HTML 不会带上原始 GIF。

</details>

<a id="data"></a>

## 数据、使用边界与许可

星级是 [本地规则](rating.js) 估计的难度；热度是 [公开榜单与动作映射](popularity_sources.js) 生成的静态参考，不是本站实时点击量，也不读取你的练习记录。榜单直接覆盖的动作与按相近动作估算的项目分开标记，具体口径见 [生成逻辑](build_popularity.js)。

代码采用 [MIT 许可](LICENSE)。动作数据来自 [exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset)，演示 GIF 的图像版权归 [Gym Visual](https://gymvisual.com/) 所有，不在 MIT 许可范围内，商用前须另查授权。工具仅供学习与计划编排，不能替代专业训练或医疗建议。
