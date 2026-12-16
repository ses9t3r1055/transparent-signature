<p align="center">
  <img src="签名工具图标.png" width="120" alt="透明签名工具图标">
</p>

<h1 align="center">透明签名工具</h1>

<p align="center">
  输入名字，直接生成<b>透明背景</b>的手写电子签名，插进 Word、PDF 就能用。<br>
  只有一个网页文件，不用安装，不用联网，电脑和手机都能用。
</p>

---

## 为什么做这个

很多签名生成软件导出的图片带白底，放进合同还要先去 Word 里处理背景，才能盖在签字线上。这个工具导出的 PNG 本身就是透明背景，下载后直接插入就行。

## 功能

### ✍️ 文字生成签名

- 输入中文名字，实时预览手写效果
- **内置 6 种开源手写字体**，打开就能用：志莽行书、流江毛草、龙藏体、马善政毛笔、站酷小薇、站酷快乐体
- 自动识别电脑上已安装的手写字体（如华文行楷、方正舒体、手札体等），一起放进字体菜单
- 支持导入自己的字体文件（`.ttf` / `.otf` / `.woff`），可以一次导入多个或整个文件夹
- 可调墨色（黑、蓝黑、纯蓝、红或自定义）、字号、笔画粗细、右倾、上扬、字距
- “随意感”让每个字的大小、角度、高低略有不同，更像真人手写；点“换一种写法”随机生成新的变化

### 🖊️ 手写签名

- 用鼠标、触控板、手指或手写笔直接签名
- 有笔锋效果：写快变细、写慢变粗；用支持压感的手写笔时按压力度变化
- 可以显示浅色底字照着描，底字不会出现在导出的图片里
- 可撤销（⌘/Ctrl + Z）、清空

### 🧽 去白底

- 把其他软件生成的白底签名图片变成透明背景
- 支持拖入、点击选择或直接粘贴（⌘/Ctrl + V），可以一次处理多张
- 可调去底强度，并且会去掉笔画边缘的白边
- 可以把签名统一改成黑色、蓝黑色等颜色
- 自动裁掉四周空白，去除细小杂点

### 通用

- 所有导出的都是**透明背景 PNG**，四周空白自动裁掉，按 3 倍分辨率导出，打印也清晰
- 提供“透明格 / 白纸 / 放到合同上看”三种预览，下载前先看效果
- 可以一键复制图片，直接粘贴到 Word
- 适配手机屏幕

## 怎么用

### 方法一：下载到电脑

1. 下载仓库里的 `透明签名工具.html`
2. 双击，用 **Chrome、Edge 或 Safari** 打开
3. 输入名字 → 选字体 → 点「下载透明 PNG」

> 不要在微信、QQ、钉钉或邮箱里直接点开预览，这些内置浏览器会禁用部分功能。先保存到电脑，再用浏览器打开。

### 方法二：在线使用（GitHub Pages）

在仓库的 **Settings → Pages** 里，把 Source 设为 `main` 分支，就能得到一个网址，手机上直接打开就能用。

建议把 `透明签名工具.html` 改名为 `index.html`，这样网址会更短：

```
https://<你的用户名>.github.io/<仓库名>/
```

### 插入 Word

插入图片后，右键图片 →「环绕文字」→「浮于文字上方」，就能把签名拖到签字线上的任意位置。

## 常见问题

**字体菜单里的字体比别人少？**
内置的 6 种字体每台设备都有。其他字体取决于这台电脑装了什么：

- **Mac**：打开「字体册」，搜索“行楷”“手札体”“魏碑”“隶变”等，右键选择「下载」，下载完刷新页面
- **Windows**：装了 Office 的电脑一般自带华文行楷、方正舒体等
- **Safari** 只允许网页使用系统自带字体，用 Chrome 或 Edge 能看到更多

**名字里有个字和其他字风格不一样？**
内置字体包含 GB2312 的 6763 个常用汉字。少见的字（如“喆”“玥”“堃”）不在其中，会自动换成楷体显示。

**点了下载没反应？**
点按钮旁边的「下载没反应？」，在弹出的图片上右键（手机上长按）保存即可，保存的同样是透明 PNG。

**页面顶部出现红色提示？**
说明浏览器版本太旧或在兼容模式下运行。360、QQ 浏览器请切换到「极速模式」，或者改用新版 Chrome / Edge。

## 隐私

所有处理都在你自己的浏览器里完成，名字、签名和图片**不会上传到任何服务器**。工具也不会联网，断网时同样可以使用。

## 关于法律效力

这个工具生成的是签名**图片**，适合日常文件、内部审批等场景。合同等对法律效力有要求的场合，通常需要使用经过认证的电子签名平台（带身份认证和时间戳），单独一张签名图片的效力可能不够。

## 文件说明

| 文件 | 说明 |
|---|---|
| `透明签名工具.html` | 工具本体，单个文件，字体已内置（约 22 MB） |
| `签名工具图标.png` / `.ico` / `.icns` | 图标，分别适用于通用场景、Windows 快捷方式、Mac |
| `fonts-license/` | 内置字体的开源许可证 |

## 字体许可

工具内置的 6 种字体都采用 [SIL Open Font License 1.1](https://openfontlicense.org)，可以免费商用。为了减小文件体积，内置时只保留了 GB2312 常用汉字，字体原有的版权和许可信息都保留在字体文件中。各字体的许可证见 [`fonts-license/`](fonts-license/)。

| 字体 | 版权 | 项目地址 |
|---|---|---|
| 钟齐志莽行书 Zhi Mang Xing | © 2018 The Zhi Mang Xing Project Authors | [googlefonts/zhimangxing](https://github.com/googlefonts/zhimangxing) |
| 钟齐流江毛草 Liu Jian Mao Cao | © 2018 The Liu Jian Mao Cao Project Authors | [googlefonts/liujianmaocao](https://github.com/googlefonts/liujianmaocao) |
| 有字库龙藏体 Long Cang | © 2018 The Long Cang Project Authors | [googlefonts/longcang](https://github.com/googlefonts/longcang) |
| 钟齐马善政毛笔楷书 Ma Shan Zheng | © 2018 The Ma Shan Zheng Project Authors | [googlefonts/mashanzheng](https://github.com/googlefonts/mashanzheng) |
| 站酷小薇 LOGO 体 ZCOOL XiaoWei | © 2018 The ZCOOL XiaoWei Project Authors | [googlefonts/zcool-xiaowei](https://github.com/googlefonts/zcool-xiaowei) |
| 站酷快乐体 ZCOOL KuaiLe | © 2018 The ZCOOL KuaiLe Project Authors | [googlefonts/zcool-kuaile](https://github.com/googlefonts/zcool-kuaile) |

导入或自动识别的其他字体，授权以各字体自己的说明为准。网上常见的叶根友、方正、汉仪等字体大多只限个人使用，商用前请先确认授权。
