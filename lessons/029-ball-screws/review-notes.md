# 029 丝杠、滚珠丝杠与直线驱动 · 制作核对记录

版本 1.0，2026-12-14。状态为 GPT 初稿，供独立审校及试读。未代替 DeepSeek 评分，未发布。未读取到个人练习成绩，先修 003、005–007、020、028 仅按课程任务单衔接。

## 资料范围与核对

- [THK · Ball Screw（滚动接触与产品结构）](https://www.thk.com/us/en/products/ball_screw/)
- [THK · Conditions of the Ball Screw（预压与刚度）](https://www.thk.com/us/en/products/ball_screw/selection/0002/)

核对 THK 关于滚动接触与预压的说明。速度以相对转数推导，扭矩从一圈功与效率定义推出。效率为虚构假设，未引用产品标称值。

## 计算与边界

600 转/分即 10 转/秒，导程 5 mm 得 50 mm/s。900 N × 0.005 m ÷ 0.90 = 5 J，除以 2π 得 0.796 N·m。10 mm 对应 1.592 N·m。习题 60 mm/s、3 s、0.955 N·m。未含加速、未计入的阻力和临界转速。滚珠在随动展开图中仅表达周转，滚珠相位不代表实物速度。

## 素材及验证

- 自绘 SVG 三幅，第三幅兼作动画静态状态。案例虚构，未使用客户图纸、照片或私有产品参数。无需联网加载字体或库。
- Chrome 无头浏览器本地打开，320、390、1280 像素宽页面检查，浏览器请求和脚本未报错。测试了字号、折叠解析、键盘启动、暂停、单步、复位、速度选择和行程末端。导程两端单圈 2/10 mm、速度 20/100 mm/s。调整了回流文字与引线。
- 待复核：独立审校员请再检查图中方向、近似条件和问答，使用目标设备试读；实际用时未测。厂商页面可能改版，交付不保证外站长期可用。

## 学习记录建议

能画出转动、平移和反力的路线，独立说明为什么加大导程会同时提高速度与所需扭矩。第 030 课可用这两条路线核对整台平台。若容易把质量填进推力栏，复习第 002、003 课的力与扭矩。 依据学生复述与独立练习再更新个人档案。

## 图文版 1.1 · 外部图版

Wikimedia Commons 来源与许可见下列文件页。使用原图或站方等比例缩略图，未改变图像内容。原有三幅 SVG 与独立动画保留。

- [BallScrews-with-detail-insets.jpg](https://commons.wikimedia.org/wiki/File:BallScrews-with-detail-insets.jpg) · Graibeard（据文件页推定） · [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/)
- [Machining Center with Linear Guides, Ballscrews and Cross Roller Bearings.jpg](https://commons.wikimedia.org/wiki/File:Machining_Center_with_Linear_Guides%2C_Ballscrews_and_Cross_Roller_Bearings.jpg) · Neerol34 · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [BallScrewNut-showing-balls-recirculating-tubes.jpg](https://commons.wikimedia.org/wiki/File:BallScrewNut-showing-balls-recirculating-tubes.jpg) · Graibeard（据文件页推定） · [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/)
