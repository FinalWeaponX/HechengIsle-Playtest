# 河城 2 · 第三十七份早饭

[Windows 1.0.1 公开试玩](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/tag/v1.0.1-playtest)　[历次版本](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases)

一艘渡船，一封要送到船长手里的信。今天可以跟着小满走，也可以先去河边，钓一尾鱼做晚饭。

**Windows 10 / 11 · 64 位 · 简体中文 · 单人**

[下载第 1 卷](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/Hecheng2-Windows-x64-1.0.1.zip.001)　[下载第 2 卷](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/Hecheng2-Windows-x64-1.0.1.zip.002)　[下载解压工具](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/Hecheng-Extract.exe)

两卷都要下载，合计约 3.06 GiB。建议留出 8 GB 可用空间。页面底部的 `Source code` 不含游戏。

## 在电脑上开始游戏

1. 把两卷和 `Hecheng-Extract.exe` 放在同一个路径较短的新文件夹，保留下载的文件名。双击解压工具，它会检查两卷并解压，无需管理员权限。
2. 也可以只下载两卷，用 7-Zip 打开 `.zip.001` 解压。第二卷会自动读入。
3. 打开 `Hecheng-Windows-x64`，双击 **Hecheng.exe**。请保留同目录所有文件，无需安装 Godot 或 Blender。

**从旧版回来**　先退出游戏，备份 `%APPDATA%\HechengIslePlaytest\saves`，将新版解压到新目录。旧档能在标题页的「读取存档」里找到。

**黑屏或画面卡顿**　退出后双击 `Hecheng-Compatibility.exe`。显卡支持 Vulkan 可选「低负担启动」。无法用 Vulkan 时，可试「旧显卡启动」，需要 OpenGL 3.3。两种模式用 1280 × 720 窗口，临时调整画质，分别限制在 45 帧和 30 帧。首次进世界或切换渲染模式时，游戏会准备场景和着色器，加载画面可能停留几十秒。请等候，避免连续启动多个窗口。解压工具和备用启动器需要 .NET Framework 4.7.2 或更高版本。

**下载安全**　程序使用项目自签证书和时间戳，Windows 可能显示未知发布者。请只从此发布页下载。系统阻止运行时，请联系发布者，不要关闭防护或安装陌生证书。

[详细说明](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/README-zh.txt) · [文件校验值](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/SHA256.txt) · [校验清单签名](https://github.com/FinalWeaponX/HechengIsle-Playtest/releases/download/v1.0.1-playtest/SHA256.txt.p7s)

项目签名证书 SHA-256　`B69468E1FDFC668A51E384ADD92FACAC7C0D4FD3DC0FAFF9E8AD14BE6030B977`

完整 ZIP 的 SHA-256　`a8fcca826761291f6334491ff70d08b241026f4706c29d5469429b1551bea26d`

## 1.0.1 更新

- 到星湾时，岸线、桥梁和街屋按距离分批载入。小地图先显示轻量图，展开后加载高清图。
- 调整秦城首次进城的模型和商铺加载，减少乘大巴时的长停顿。保留原有票价与行程时间。
- 优化椰风岛泳池地形生成和船只停泊时的水面更新。
- 增加两个备用启动选项，修复旧显卡模式下部分模型、灯光和鱼体的着色参数超限。

## 想先去哪儿

- **钓一尾晚饭。** 按 `I` 装上鱼竿和鱼篓，到钓台面向水面按 `E`。按住空格，松手抛竿。漂尖轻点时先等等，完全没入水面再按住空格收线。鱼冲刺时松手卸力，转向后再收。按 `Q` 可切换自动卸力。收竿后按 `Tab`，点「海风小灶」里的「鱼案」。冰盒留个空位，选净肉至少 240 克的鱼，点「亲手分切」，按空格落刀。小鱼可以整尾做菜。
- **上街接份活。** 工作日早上 6 点起，赶在 9 点前到河城科技前台打卡能拿全薪，再挑一张当天能办完的工单。物流驿站门外的货运看板有轻件，步行进橙圈就能签收。有了厢式货车，遇到「五金零件」就先选车再接单，从「在途」点「捎一程」，拼好箱再封车。经营和职业做到后期，门店账和项目回款都能派上用场。
- **去椰风学潜水。** 钓鱼到 3 阶或运输到 2 阶后过桥，到椰风岛东南角的蓝洞潜水中心找阿汐。上课时按空格跳水，按住 `C` 潜到 3 米，松开等 8 秒，再按住空格上浮。领证后回到水下，轻按 `R` 取景，再按一次拍照。试着在粉色和蓝色海葵里各拍一条探头的小丑鱼。
- **坐水巴游星湾。** 在椰风西港下车，找绿白顶棚的岗亭，免费坐到老海关。跟布鲁诺拍下第一张运河照，沿石池边走到栈桥，停一会儿听听缆绳声。首次到访时可能短暂卡顿。
- **去雾灯飞一圈。** 主线拿齐三封推荐函后，在椰风西港坐渡轮。去旧港找老林，搭天梯上霓虹街，找招牌工坊的霓叔办通行证，坐磁浮到天穹。到空港驾照亭找凌霄，报名费 8,000 岛币。通过三课后，到停机台旁的航线牌比较河城和椰风的客货需求。想进雾港飞行队，可以在星尘电玩厅的同名街机单局拿到 9,000 分，再去数据塔大堂找艾达。通过首场正式行动后，就能在秘密机库用「练习」重飞。试着分辨锁定、蓄力、从左边或右边擦过的火力和破盾声。

`WASD` 移动 · `E` 互动 · `M` 地图 · `V` 换视角 · `Esc` 保存和设置。找不到下一步就翻小地图旁的「路线手册」。岸上能自由行动时可手动存档，船上过夜不更新自动档，回港后记得手动保存。

换乘旋翼机和天阙时，可以听到两套不同的引擎声。想听得更清楚，可在设置里分别调「环境与音效」「环境音」和音乐。

[填写试玩反馈](https://github.com/FinalWeaponX/HechengIsle-Playtest/issues/new?title=%5B1.0.1%5D%20&body=%E7%B3%BB%E7%BB%9F%E7%89%88%E6%9C%AC%E4%B8%8E%E6%98%BE%E5%8D%A1%E5%9E%8B%E5%8F%B7%0A%0A%E5%90%AF%E5%8A%A8%E6%96%B9%E5%BC%8F%EF%BC%88%E6%99%AE%E9%80%9A%20%2F%20%E4%BD%8E%E8%B4%9F%E6%8B%85%20%2F%20%E6%97%A7%E6%98%BE%E5%8D%A1%EF%BC%89%E4%B8%8E%E6%96%B0%E6%A1%A3%E6%88%96%E6%97%A7%E6%A1%A3%0A%0A%E5%9C%B0%E7%82%B9%E3%80%81%E6%B8%B8%E6%88%8F%E5%86%85%E6%97%B6%E9%97%B4%E4%B8%8E%E6%93%8D%E4%BD%9C%0A%0A%E9%81%87%E5%88%B0%E7%9A%84%E6%83%85%E5%86%B5%E3%80%81%E6%8C%81%E7%BB%AD%E5%A4%9A%E4%B9%85%EF%BC%8C%E8%83%BD%E5%90%A6%E9%87%8D%E5%A4%8D%0A%0A%E8%BF%99%E9%87%8C%E7%9A%84%E5%8F%8D%E9%A6%88%E4%BC%9A%E5%85%AC%E5%BC%80%E6%98%BE%E7%A4%BA%EF%BC%8C%E8%AF%B7%E5%8B%BF%E4%B8%8A%E4%BC%A0%E5%AD%98%E6%A1%A3%E3%80%81%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E6%88%96%E7%A7%81%E4%BA%BA%E7%85%A7%E7%89%87%E3%80%82) · [查看已知问题](https://github.com/FinalWeaponX/HechengIsle-Playtest/issues)

遇到卡顿或启动异常时，请注明 Windows 版本、显卡型号、启动方式、所在地点和操作步骤。这里的反馈公开可见，请遮挡个人信息，勿上传存档和私人照片。
