# 034 气缸与气动执行机构 · 制作核对记录

版本 1.0，2026-12-14。状态为 GPT 初稿，供独立审校及试读。未代替 DeepSeek 评分，未发布。未读取到个人练习成绩，先修 001–003、005、007、023 仅按课程任务单衔接。

## 资料范围与核对

- [SMC · Air Cylinders Model Selection（伸缩方向与缸径选取）](https://ca01.smcworld.com/catalog/BEST-technical-data-en/pdf/6-2-1-m21-43-tech_en.pdf)
- [Festo · One-way flow control valves VFOH（进排气节流，第 4 页）](https://ftp.festo.com/Public/PNEUMATIC/SOFTWARE_SERVICE/Documentation/2022/US/VFOH_ENUS.PDF#page=4)

对照 SMC 选型资料的伸缩力分类及 Festo 排气节流原理。以圆面积、压力定义和扫掠体积推导。未引用厂家实测曲线。

## 计算与边界

40/20 mm 圆面与环面为 400π、300π mm²。表压 0.5/0 MPa 时两方向得 628.32、471.24 N。伸出背压 0.1 MPa 得 170π ≈ 534.07 N。100 mm/s 对应 7.540 L/min。习题 321.7 N、241.3 N、约 3 秒。换向维持位置，省略动态建压；流量为腔内值，非标准状态。

## 素材及验证

- 自绘 SVG 三幅，第三幅兼作动画静态状态。案例虚构，未使用客户图纸、照片或私有产品参数。无需联网加载字体或库。
- Chrome 无头浏览器本地打开，320、390、1280 像素宽页面检查，浏览器请求和脚本未报错。测试了字号、折叠解析、键盘启动、暂停、单步、复位、速度选择和行程末端。换向后从 100% 单步至 90%。表压 0.20/0.60 MPa 对应 251.3/754.0 N，流量两端对应 25/150 mm/s。
- 待复核：独立审校员请再检查图中方向、近似条件和问答，使用目标设备试读；实际用时未测。厂商页面可能改版，交付不保证外站长期可用。

## 学习记录建议

能在空白剖面上标出两条气路，分别计算两侧的力，并说明为什么流量必须注明状态。第 035 课把空气换成液体时，比较同一面积扫过的体积以及介质压缩性的影响。若压力单位仍不熟，先回看一平方毫米上的力。 依据学生复述与独立练习再更新个人档案。

## 图文版 1.1 · 外部图版

Wikimedia Commons 来源与许可见下列文件页。使用原图或站方等比例缩略图，未改变图像内容。原有三幅 SVG 与独立动画保留。

- [Pneumatic cylinder.jpg](https://commons.wikimedia.org/wiki/File:Pneumatic_cylinder.jpg) · Grummelbacke · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [Pressure gauge.jpg](https://commons.wikimedia.org/wiki/File:Pressure_gauge.jpg) · Omnibus-Trip · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- [A pneumatic cylinder (Max. press 1.0MPa).jpg](https://commons.wikimedia.org/wiki/File:A_pneumatic_cylinder_%28Max._press_1.0MPa%29.jpg) · Jonashtand · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [Festo History Pneumatics.jpg](https://commons.wikimedia.org/wiki/File:Festo_History_Pneumatics.jpg) · Festo · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
