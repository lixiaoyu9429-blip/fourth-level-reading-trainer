<a id="english"></a>

# Fourth-Order Leveling Staff Trainer

A web page for training and testing fourth-order leveling staff readings on the red and black faces, and for filling the station book that goes with them.

**Live demo:** <https://lixiaoyu9429-blip.github.io/fourth-level-reading-trainer/>

The interface is in Chinese, in the wording of a field book. [简体中文](#zh)

## Background

Leveling finds the height difference between two points. The instrument sets a horizontal line of sight. A graduated staff is held on the rear point (the backsight, 后视) and on the forward point (the foresight, 前视). The difference of the two middle-hair readings is the height difference for that setup, called a station (测站).

Fourth-order leveling (四等水准) is a routine precision grade in Chinese engineering surveys. Control for power projects, including lines and substations, is often run to this grade. The observation method on this page is the middle-hair method (中丝读数法).

A pair of double-faced staffs carries two scales:

- **Black face (黑面).** The main scale. You read three hairs: upper stadia (上丝), middle (中丝), and lower stadia (下丝). The gap between the upper and lower hairs is the stadia intercept. With readings in millimetres, sight distance in metres is `(upper − lower) / 10`.
- **Red face (红面).** The same graduations, shifted by a known constant K. This page defaults to 4687 mm and 4787 mm for the pair, 100 mm apart. You read the middle hair only. Red minus black should come back to K. The 100 mm offset between the rods keeps that check meaningful after the two rods swap places from station to station.

The book for the station then carries the sight distances, the back-minus-fore distance difference and its running total, the red-black check (`K + black − red`), the black-face and red-face height differences, and their mean. Those are the checks a surveyor makes before leaving the station.

This page is that station, in the browser: a round eyepiece, a 3 m double-faced staff, and an observation table laid out like the field book. It was built by a power-engineering surveyor as a practical rehearsal tool, with AI assistance. See [Built with AI assistance](#ai-note).

## Features

### Practice and test

- **练习模式 (practice).** One station at a time. **新测站** draws another station and swaps which rod constant is on the backsight. **提交复核** grades the station and counts it toward the accuracy in the header. **显示答案** shows the key and the checks, and leaves that accuracy unchanged.
- **测验模式 (test).** **生成测验** builds a run of stations, 12 by default and from 1 to 30. The two rods alternate every station, which is the usual field order. **上一站** and **下一站** move along the run. The cumulative distance difference carries forward from the stations before the one on screen. **交卷** grades every station, including blanks, then locks the book.
- The four face buttons switch freely among backsight black, backsight red, foresight black, and foresight red. **上一项** and **下一项** step through them. Focusing a reading cell switches the eyepiece to that face.
- Editing a practice reading clears the review, so the station can be submitted again. After **交卷**, the test book is locked. **重新测验** draws a new run.

### The book and the checks

Staff readings are 4-digit millimetres (`1462` is 1.462 m). Calculated cells are typed in the units of the book. A Chinese comma (`，`) is accepted as a decimal point. The notes cell (备考) is saved with the station and written into exports. Grading uses the other cells.

On submit, reveal, or hand-in, each staff reading is compared with the eyepiece, inside the reading tolerance. Each calculated cell is compared with the arithmetic of the readings you typed. The allowance is half of the last place written: 0.05 m on distances written to 0.1 m, 0.5 mm on the K checks, 0.0005 m on the height differences written to 0.001 m, and 0.00005 m on the mean written to 0.0001 m. Cells inside tolerance turn green; cells outside it turn red.

The check panel then reports:

- reading error against the staff
- backsight and foresight length
- back-minus-fore distance difference
- cumulative distance difference (this station alone in practice; the running total in a test)
- red minus black minus K, on each rod
- black-face height difference, shown for reference
- the discrepancy between the black-face and red-face height differences (this is the height check that can fail the station)

In the third-order preset the red-black lines are labeled 基辅分划（黑红面）, the name used for that grade.

### Eyepiece

The window is a round telescope view with the three hairs labeled. Their spacing follows a DS3-style field: the stadia interval is about 40% of the view. The staff is drawn as a 3 m rod, with decimetre figures, an E-pattern on each lower 5 cm, and 1 cm bars above it. The red face is the black scale plus that rod’s constant, and the scale stops at the end of the 3 m rod. Sight lengths are drawn on a 0.1 m step.

The page and the eyepiece share a scene, and the scene crossfades when the target changes. Backsight and foresight use neighboring scenes. The six scenes are Hangzhou settings: Broken Bridge on West Lake, Gongchen Bridge and the canal, the Qiantang River, Xixi Wetland, Xianghu, and Liangzhu. They are generated images, described in [`assets/backgrounds/CREDITS.txt`](assets/backgrounds/CREDITS.txt).

### Records, replay, and export

Everything stays in this browser (`localStorage`). The header shows the mode, stations completed or passed, accuracy, and the number of missed stations.

**最近记录** lists the latest tests, practice stations, and missed stations. The text export includes the stored practice and test history (up to 120 and 60) and the 30 most recent missed stations. The browser keeps up to 60 missed stations.

- **查看** replays a saved snapshot read-only. Replay is available when the record has a snapshot.
- **补练** reloads a missed station in practice with an empty book.
- **导出成绩** downloads `水准尺黑红面读数训练成绩.txt`, a plain-text summary of practice, tests, and recent mistakes.
- **导出Word**, on a test that has a snapshot, fills the bundled handbook and downloads `四等水准观测记录表-<time>.docx` (or `三等…` when that preset was active). Readings go in as you typed them, with a space after the metre digit. The template has six tables of six stations, which covers the longest test the page will generate (30).
- **清空记录** asks for confirmation, then deletes practice, tests, and missed stations.

### Review settings

Two presets fill the limits. Any value can still be edited. Edits are kept in this browser as you type, and editing a limit clears the open review. **保存设置** stamps the panel with the save time. **恢复默认** returns the fourth-order column and clears the open review.

| Check | Fourth order (四等水准) | Third order, middle hair (三等水准) |
| --- | --- | --- |
| Rod constants | 4687 mm and 4787 mm | 4687 mm and 4787 mm |
| Sight length | ≤ 100 m | ≤ 75 m |
| Back − fore | ≤ 5 m | ≤ 3 m |
| Cumulative difference | ≤ 10 m | ≤ 6 m |
| Staff reading | ± 5 mm | ± 3 mm |
| Red − black − K | ± 3 mm | ± 2 mm |
| Height-difference discrepancy | ± 5 mm | ± 3 mm |
| Test length | 12 stations | 12 stations |

Drawn sights stay inside the fourth-order 100 m cap. The third-order cap is 75 m, and a drawn sight can be longer than that, so under the third-order preset the sight-length check can fail on a correct reading.

## Screenshot

Practice mode, desktop width: black-face backsight in the eyepiece, with the observation book and the check panel. Sight length, rod constants, and the scene change with each station.

![Practice screen: a round eyepiece on the black face of a leveling staff, beside an empty fourth-order observation table](docs/practice-screen.png)

## How to use

**Practice**

1. Open the page. A first visit opens in 练习模式, on 后视黑面. A return visit restores the mode, the station, and the book saved in this browser.
2. Read the black face at the upper, middle, and lower hairs, for the backsight and the foresight. Type each reading as 4 millimetre digits.
3. Switch to each red face and read the middle hair only.
4. Fill the calculated cells by hand: distances, `K + black − red`, height differences, the mean, the distance difference, and the cumulative difference.
5. Press **提交复核**. The result lists each miss. **显示答案** writes the true staff reading under each reading cell, and under each calculated cell the figure that follows from the readings in the book.
6. Press **新测站** for another setup. The rod constants swap.

**Test**

1. Set **测验站数** when you want a length other than 12, then press **生成测验**. Switching to **测验模式** opens the run that is already generated.
2. Work the stations in order. The cumulative difference on station 2 already includes station 1.
3. Press **交卷**. The header shows stations passed and accuracy. Passed stations are those whose readings, calculated cells, and limit checks all sit inside tolerance.

**Afterwards**

Replay a row from **最近记录**, reload a missed station with **补练**, export the text summary, or export a test to Word. Adjust limits under **复核设置** when you want a tighter or looser rehearsal than the preset.

## Run locally

No install and no build. From the repository root:

```bash
python3 -m http.server 8080
```

Open <http://localhost:8080/>.

Opening `index.html` directly also works. Records stay in the browser, and the Word template is embedded in the page, so export does not need a server.

The live demo is this same repository on GitHub Pages. [`.nojekyll`](.nojekyll) is present so `assets/` is served as stored.

## Tech stack

- One static page, [`index.html`](index.html): HTML, CSS, and JavaScript, with no framework and no build step
- Browser `localStorage` for settings, the station in progress, and history
- Vendored [JSZip](assets/vendor/jszip.min.js) to fill a Word handbook from [`assets/templates/fourth-level-handbook.docx`](assets/templates/fourth-level-handbook.docx) (also embedded for offline export)
- System fonts, including PingFang SC and Microsoft YaHei
- A layout that stacks to one column on a narrow screen

<a id="ai-note"></a>

## Built with AI assistance

A power-engineering surveyor built this page, with AI assistance, as a rehearsal tool for field work. The eyepiece scenes are AI-generated images of Hangzhou paths and bridges; the notes in [`assets/backgrounds/CREDITS.txt`](assets/backgrounds/CREDITS.txt) describe each one. The station rules, the book, and the tolerances are ordinary leveling practice. Specifications, instrument checks, and the book from a real line stay with the survey on site.

---

<a id="zh"></a>

# 简体中文

用于训练和测验四等水准红黑面读数，并填写对应测站手簿的网页。

**在线演示：** <https://lixiaoyu9429-blip.github.io/fourth-level-reading-trainer/>

界面为中文，用词与外业手簿一致。[English](#english)

## 背景

水准测量测的是两点高差。仪器把视线置平，后视点立后尺，前视点立前尺。两尺中丝读数之差，就是这一测站的高差。

四等水准是工程测量里常用的一个精度等级。电力工程的控制测量，包括线路和变电站，经常做到这一等。本页采用中丝读数法。

一对双面水准尺有两套刻度：

- **黑面。** 基本分划。读上丝、中丝、下丝。上丝与下丝的间隔是视距间隔。读数以毫米计时，视距（米）= `(上丝 − 下丝) / 10`。
- **红面。** 同一套刻度加上一个已知常数 K。本页默认一对尺为 4687 mm 和 4787 mm，相差 100 mm。红面只读中丝。红面读数减去黑面读数，应当回到 K。两尺相差 100 mm，测站之间前后尺对调之后，这项检核仍然对得上该尺自己的常数。

测站手簿还要记下前后视距、前后视距差及其累计、红黑面检核（`K + 黑 − 红`）、黑面高差、红面高差和高差中数。这些就是离开测站之前用来抓住读错的项目。

这个网页把一个测站放进浏览器：圆形瞄准窗、一把 3 m 双面尺，和一张结构与外业记录表一致的观测表。作者是一名电力工程测量员，借助 AI 做可以在作业前拿来排练的工具。说明见[用 AI 协助完成](#ai-note-zh)。

## 功能

### 练习与测验

- **练习模式。** 一次一个测站。**新测站**再生成一站，并交换后尺所用的尺常数。**提交复核**给这一站评分，并计入页眉上的正确率。**显示答案**只显示答案和校核，页眉上的正确率保持不变。
- **测验模式。** **生成测验**连续生成若干测站，默认 12 站，可设 1 到 30 站。每一站交替使用两把尺，与外业前后尺轮换一致。用**上一站**、**下一站**移动。累计视距差从前面各站带入当前站。**交卷**给每一站评分，空白站也计入，然后锁定记录表。
- 四个尺面按钮可以自由切换后视黑面、后视红面、前视黑面、前视红面，也可用**上一项**、**下一项**顺次切换。点进某个读数格时，瞄准窗会跟着切到对应尺面。
- 练习中改动读数会清掉本次复核，这一站可以再次提交。**交卷**之后测验记录表锁定。**重新测验**会重新生成一整套测站。

### 手簿与校核

尺面读数输入 4 位毫米整数（`1462` 即 1.462 m）。计算格按手簿本身的单位手算填入。全角逗号（`，`）会按小数点处理。备考格随测站保存，并写入导出文件；评分看的是其余各格。

提交复核、显示答案或交卷之后，每个尺面读数按瞄准窗上的真值、在读数限差内评分。每个计算格按你所填读数推算的结果评分。容许差是所写末位的一半：视距写到 0.1 m，容许 0.05 m；K 的检核容许 0.5 mm；两个高差写到 0.001 m，容许 0.0005 m；高差中数写到 0.0001 m，容许 0.00005 m。限差以内的格子呈绿色，超出的呈红色。

自动校核列出：

- 尺面刻度读数误差
- 后视距、前视距
- 前后视距差
- 累计视距差（练习时只计本站；测验时为前面各站的累计）
- 每把尺的红面 − 黑面 − K
- 黑面高差，供对照
- 黑面高差与红面高差之差（这一项超限会使测站不通过）

三等预设下，红黑面两项改用该等级的用语：基辅分划（黑红面）。

### 瞄准窗

窗口是圆形望远镜视场，三根丝标有上丝、中丝、下丝。丝距按 DS3 水准仪的视场比例绘制，视距丝间隔约占视场的 40%。尺子按 3 m 双面尺绘制：分米数字、每分米下半段的 E 型分划、上半段的 1 cm 色条。红面等于黑面位置加上该尺常数，刻度停在 3 m 尺的尽头。视距按 0.1 m 的步长生成。

页面背景与瞄准窗是同一场景，切换目标时交叉淡入。后视和前视使用相邻的两张场景。六张图都是杭州：西湖断桥、拱宸桥与运河、钱塘江、西溪湿地、湘湖、良渚。这些图是生成图像，说明写在 [`assets/backgrounds/CREDITS.txt`](assets/backgrounds/CREDITS.txt)。

### 记录、回放与导出

全部记录留在本机浏览器（`localStorage`）。页眉显示当前模式、已练或已通过的测站、正确率，以及错站数。

**最近记录**列出最近的测验、练习测站和错站。文本导出包含已保存的练习和测验（最多 120 条和 60 条），以及最近 30 条错站。浏览器里最多保留 60 条错站。

- **查看**以只读方式回放。记录里保存了快照时可以回放。
- **补练**把错站放回练习模式，记录表清空，重新填写。
- **导出成绩**下载 `水准尺黑红面读数训练成绩.txt`，内容为练习、测验和近期错站的纯文本摘要。
- 带快照的测验可以**导出Word**。页面把手簿模板填好后下载 `四等水准观测记录表-<时间>.docx`；当时用的是三等预设时，文件名以 `三等` 开头。读数按手簿习惯写入，米位数字后空一格。模板共六张表，每张六个测站，覆盖本页最长的 30 站测验。
- **清空记录**会先确认，再删除练习、测验和错站。

### 复核设置

两个预设会填入整组限差，之后仍可逐项修改。修改会随输入保存在本机，改动限差会清掉当前复核。**保存设置**在面板上记下保存时间。**恢复默认**回到四等一列，并清掉当前复核。

| 项目 | 四等水准 | 三等水准（中丝读数法） |
| --- | --- | --- |
| 尺常数 | 4687 mm 与 4787 mm | 4687 mm 与 4787 mm |
| 视距 | ≤ 100 m | ≤ 75 m |
| 前后视距差 | ≤ 5 m | ≤ 3 m |
| 累计视距差 | ≤ 10 m | ≤ 6 m |
| 尺面读数 | ± 5 mm | ± 3 mm |
| 红 − 黑 − K | ± 3 mm | ± 2 mm |
| 高差之差 | ± 5 mm | ± 3 mm |
| 测验站数 | 12 | 12 |

生成的视距都在四等 100 m 上限以内。三等上限是 75 m，生成的视距可以长于 75 m，因此在三等预设下，读数正确仍可能通不过视距这一项。

## 截图

桌面宽度下的练习模式：瞄准窗里是后视黑面，右侧是观测记录表和自动校核。视距、尺常数和背景场景每次生成都会变。

![练习界面：圆形瞄准窗中的水准尺黑面，旁边是一张空白的四等观测记录表](docs/practice-screen.png)

## 怎么用

**练习**

1. 打开页面。第一次打开时进入练习模式，瞄准窗停在后视黑面。再次打开时，会恢复本机浏览器里保存的模式、测站和记录表。
2. 后视、前视的黑面各读上丝、中丝、下丝，每项输入 4 位毫米数字。
3. 切到两个红面，只读中丝。
4. 手算并填入计算格：前后视距、`K + 黑 − 红`、黑红面高差、高差中数、视距差和累计视距差。
5. 按**提交复核**。未通过的项目会逐条列出。**显示答案**在每个读数格下写出尺上的真值；计算格下写出由当前读数推出的数值。
6. 按**新测站**进入下一站，两把尺的常数对调。

**测验**

1. 测验站数默认 12。要改长度时，先改**测验站数**，再按**生成测验**。切到**测验模式**打开的是已经生成的那一套。
2. 按测站顺序填写。第 2 站的累计视距差已经包含第 1 站。
3. 按**交卷**。页眉给出通过测站数和正确率。读数、计算格和各项限差都在容许范围内，这一站才算通过。

**之后**

在**最近记录**里回放，用**补练**重做错站，导出文本成绩，或把一次测验导出为 Word。想把限差收紧或放宽时，在**复核设置**里改。

## 本地运行

无需安装，也无需构建。在仓库根目录执行：

```bash
python3 -m http.server 8080
```

打开 <http://localhost:8080/>。

直接打开 `index.html` 也可以。记录保存在浏览器里，Word 模板已经嵌在页面中，导出不依赖服务器。

在线演示就是本仓库的 GitHub Pages。[`.nojekyll`](.nojekyll) 用来让 `assets/` 按原样发布。

## 技术栈

- 单个静态页面 [`index.html`](index.html)：HTML、CSS、JavaScript，没有框架，也没有构建步骤
- 用浏览器 `localStorage` 保存设置、进行中的测站和历史记录
- 内置 [JSZip](assets/vendor/jszip.min.js)，把 [`assets/templates/fourth-level-handbook.docx`](assets/templates/fourth-level-handbook.docx) 填成 Word 手簿（另有一份嵌在页面里，供离线导出）
- 使用系统字体，包括苹方和微软雅黑
- 窄屏时布局改为单列

<a id="ai-note-zh"></a>

## 用 AI 协助完成

本页由一名电力工程测量员在 AI 协助下完成，用来在外业之前排练读数和测站计算。瞄准窗里的场景是生成的杭州道路与桥边图像，每张图的说明见 [`assets/backgrounds/CREDITS.txt`](assets/backgrounds/CREDITS.txt)。测站规则、手簿和限差来自常规水准作业。规范、仪器检验和一条实测水准路线的手簿，仍留在现场作业里。
