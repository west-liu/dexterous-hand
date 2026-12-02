# 报名表单填写文案 Registration Pitch

仓库作品链接：<https://github.com/west-liu/dexterous-hand>

## 1. Tell us about yourself · 自我介绍（机器人经验 + 最得意作品链接 + 社交账号）

**English**

> West Liu — full-stack / AI engineer and hardware maker based in Shenzhen. Hands-on robotics: I designed and built a vision-follow dexterous hand across two iterations (ESP32-D0WD-V3 + 4× MG90S servos). The PC webcam runs 21-point hand landmark tracking, maps each finger's bend to a 0–135° servo target over 115200 serial, and I shipped a cross-platform Windows / macOS follow app with persistent multi-hand tracking, occlusion hold, zero-point / pulse-width calibration, and a documented firmware protocol (HELLO / CFG / ARM / SET / STOP / PING). I also did the 3D-printed finger linkage, servo assembly and power wiring myself.
>
> Most impressive build (repo + demo videos): https://github.com/west-liu/dexterous-hand
>
> LinkedIn / X: [待补充] · WeChat: [待补充]

**中文对照**

> West Liu，深圳全栈 / AI 工程师与硬件创客。机器人实操：独立完成两期视觉跟随灵巧手（ESP32-D0WD-V3 + 4 个 MG90S 舵机）。电脑摄像头做 21 点手部关键点识别，四指弯曲度经 115200 串口映射为 0–135° 舵机目标；交付跨平台 Windows / macOS 跟随 App，支持多手持续跟踪、遮挡保持、零位与脉宽标定，固件协议完整留档（HELLO / CFG / ARM / SET / STOP / PING）。3D 打印指节连杆、舵机装配与供电接线均自行完成。
>
> 最得意作品（仓库 + 演示视频）：https://github.com/west-liu/dexterous-hand
>
> LinkedIn / X：[待补充] · 微信：[待补充]

## 2. What will you build with a robot arm and Dream-1? · 用机械臂和 Dream-1 做什么

**English**

> I'll use Dream-1 as the perception-and-decision layer on top of a robot arm plus my dexterous hand: camera / eye-in-hand sensing → Dream-1 understands the object and hand intent → the arm moves to the target and the hand grasps or releases in a closed loop. First demo: gesture- or object-guided pick-and-place — follow a hand gesture to grab an item and place it on a tray — reusing the servo mapping, zero-point calibration and serial protocol already validated on the dexterous hand. I own the hardware integration, firmware / serial debugging and desktop app side; Dream-1 handles scene understanding and manipulation planning.

**中文对照**

> 把 Dream-1 作为机械臂 + 灵巧手之上的感知与决策层：摄像头 / 臂载视觉采集 → Dream-1 理解物体与手部意图 → 机械臂到位、灵巧手闭环抓取 / 释放。首个演示做手势或物体引导的抓取摆放：跟随手势拿起物品放到托盘上，复用已在灵巧手上验证过的舵机映射、零位标定与串口协议。我负责硬件集成、固件 / 串口调试与桌面端 App；Dream-1 负责场景理解与操作规划。

## 3. 其余字段

- **[Builders] Robot · 参赛者机器人**：按现场实际情况选择（自带机械臂 / 现场提供 / 无）。
- **Dream Labs 账户邮箱**：填在 platform.dreamlabs.ai 注册的团队邮箱（每队一个，12 月 2 日前）。
- **WeChat / WhatsApp**：填常用微信号，便于活动通知。
