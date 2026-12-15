# 047 车床与车削加工 · 制作核对记录

版本 1.0，2026-12-14。状态为 GPT 初稿，供独立审校及试读。未代替 DeepSeek 评分，未发布。未读取到个人练习成绩，先修 001–007、016、020、046 仅按课程任务单衔接。

## 资料范围与核对

- [MIT OpenCourseWare · Lathe（车床结构、端面及外圆加工）](https://ocw.mit.edu/courses/2-670-mechanical-engineering-tools-january-iap-2004/9fbd7102d7b4c0e533ef37679d719ac0_lathe.pdf)
- [LinuxCNC 2.7 · G Codes（G7、G8、G33，控制器实例）](https://www.linuxcnc.org/docs/2.7/html/gcode/g-code.html)

对照 MIT 车削材料的端面与尾座说明，以及 LinuxCNC 的直径、半径模式。机床图仅用一种刀架方向。数值为几何与工时题设，不是切削用量推荐。

## 计算与边界

15 → 11 → 10 mm，半径 7.5 → 5.5 → 5 mm。分别减 2、0.5 mm。20 mm ÷ (500×0.2 mm/min) = 0.2 min = 12 秒。习题半径差 1.5 和 0.5 mm，工时 30 秒。动画另用放大的 1 mm/转，不对应选刀或实际转速。

## 素材及验证

- 自绘 SVG 三幅，第三幅兼作动画静态状态。案例虚构，未使用客户图纸、照片或私有产品参数。无需联网加载字体或库。
- Chrome 无头浏览器本地打开，320、390、1280 像素宽页面检查，浏览器请求和脚本未报错。测试了字号、折叠解析、键盘启动、暂停、单步、复位、速度选择和行程末端。核对 10 圈终点位移 10 mm、单步 0.25 mm。
- 待复核：独立审校员请再检查图中方向、近似条件和问答，使用目标设备试读；实际用时未测。厂商页面可能改版，交付不保证外站长期可用。

## 学习记录建议

能在空白轴图上画出夹持端、旋转轴线和刀尖路径，说明为什么直径变化是径向去除量的两倍。第 048 课换成刀具旋转时，用同一方法判断哪些表面能加工。若仍把进给当成切深，回看动画中刀尖的两个方向。 依据学生复述与独立练习再更新个人档案。

## 图文版 1.1 · 外部图版

Wikimedia Commons 来源与许可见下列文件页。使用原图或站方等比例缩略图，未改变图像内容。原有三幅 SVG 与独立动画保留。

- [Conventional-lathe.jpg](https://commons.wikimedia.org/wiki/File:Conventional-lathe.jpg) · Greudin · 公有领域
- [Metalworking lathe.jpg](https://commons.wikimedia.org/wiki/File:Metalworking_lathe.jpg) · Jakub Rychecký · [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)
- [Lathe Chuck.jpg](https://commons.wikimedia.org/wiki/File:Lathe_Chuck.jpg) · Andrew Magill · [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)
- [Single Point Threading.jpg](https://commons.wikimedia.org/wiki/File:Single_Point_Threading.jpg) · David English · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
