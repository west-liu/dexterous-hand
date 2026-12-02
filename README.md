# ESP32 视觉跟随灵巧手 · Vision-Follow Dexterous Hand

两期硬件 + 软件迭代记录（2026-10-17 / 2026-10-24）：电脑摄像头识别手部关键点，实时映射到 ESP32 驱动的四指 MG90S 舵机灵巧手，配套 Windows / macOS 桌面跟随 App。

> A webcam-tracked dexterous hand: hand landmarks from the PC camera are mapped in real time to four MG90S servos driven by an ESP32, with a cross-platform desktop follow app.

## 演示视频 Demo

| 视频 | 说明 |
| --- | --- |
| [demo/session1-vision-hand.mp4](demo/session1-vision-hand.mp4) | 第一期：视觉跟随原型（10-17） |
| [demo/session2-assembly-1.mp4](demo/session2-assembly-1.mp4) | 第二期：机械装配实录（10-24） |
| [demo/session2-assembly-2.mp4](demo/session2-assembly-2.mp4) | 第二期：装配与接线实录（10-24） |
| [demo/session2-follow.mp4](demo/session2-follow.mp4) | 第二期：摄像头跟随效果 |

## 硬件清单 BOM

- 主控：ESP32-D0WD-V3，4 MB Flash
- 舵机：MG90S Micro Servo × 4（食指 / 中指 / 无名指 / 小拇指），拇指暂不控制，仅在骨架中显示
- 舵机引脚：食指 GPIO25、中指 GPIO26、无名指 GPIO27、小拇指 GPIO14
- 通信：USB 串口，115200 波特率，自动发现端口，支持拔插刷新
- 供电：舵机独立供电，与 ESP32 共地；测试用直流稳压电源调压至约 5 V / 1 A
- 结构：3D 打印指节 + 摇臂 + M2.5 内六角螺丝 + 金属球头拉杆

## 功能特性 Features

- 摄像头本机识别手部 21 个关键点并叠加骨架，画面镜像，骨架坐标与缩放贴合手部
- 四指弯曲程度分别映射到机械手 0–135°，支持张开手掌绑定、可选握拳标定
- 多人 / 多手入画时持续跟踪首个目标；目标短暂遮挡时保持上一目标，消失一段时间后自动改选可见手；手动暂停后不擅自恢复
- 低延迟处理：丢弃积压帧、去掉人为缓动与角度爬坡；电脑端 50 Hz 发送目标，板端收到有效目标后立即更新 PWM
- 界面区分「手势识别角度」（未连接 / 未跟随 / 暂停时仍实时更新）与「机械手发送目标」（未输出 / 未识别状态单独显示）
- 控制项：串口选择、连接状态、绑定、开始跟随、暂停保持、回到伸直零位、停止释放、角度范围选择、四指端点设置、单指小步测试；空格键停止输出

## 文档 Docs

- [接线教程 Wiring Guide](docs/02-wiring-guide.md)
- [舵机与指节装配 Servo & Finger Assembly](docs/03-servo-assembly.md)
- [App 需求与固件协议规格 App Spec & Firmware Protocol](docs/04-app-spec.md)
- [第一期提示词记录 Session 1 Prompt](docs/05-session1-prompt.md)
- [报名表单文案 Registration Pitch](docs/registration-pitch.md)

## 关键标定 Calibration

- 完全伸直定义为机械零位 0°；顺时针弯曲 135° 为完全蜷缩；默认范围 0–135°，可选 0–90° 限幅
- 本只机械手四指伸直零位脉宽均为 2417 µs；脉宽每减小约 5.556 µs 对应名义顺时针 1°：
  - 0°：2417 µs
  - 90°：1917 µs
  - 135°：1667 µs
- PWM 频率 50 Hz；伸直零位已经实物确认，弯曲端点脉宽需实物复核
- MG90S 无位置反馈，发送目标 / 应答 / 累计指令不等于实测位置；以上脉宽仅适用于这只已标定的手，其他手必须重新标定

## 固件协议 Firmware Protocol

| 指令 | 说明 |
| --- | --- |
| `HELLO` | 板端应答 `HAND4 V2 FAST 25 26 27 14` |
| `CFG` | 设置四指起止脉宽，仅在输出关闭时可配置 |
| `ARM` | 按已配置零位启用输出 |
| `SET a b c d` | 设置四指目标；SET 的 0–90 为插值刻度，对应界面 0–135°，发送值 = 界面角度 × 90 ÷ 135 |
| `STOP` | 关闭 PWM、释放输出 |
| `PING` | 板端应答 `PONG` |

- 默认 CFG：每指 2417 → 1667 µs
- 暂停保持 / 遮挡保持期间继续发送有效 SET；板端超过 600 ms 未收到有效 SET 会释放输出，PING 不能替代运动保活

## 设计流程白板 Whiteboard

[reference/黑板.jpg](reference/黑板.jpg) 记录了本期工作坊的流程与要点：3D 建模 → 3D 打印 Prototype → 组装接线 → Coding → 测试 → Prototype（不满意则 Redesign 回到建模）。

- 主控：ESP32（CH340D / WROOM），信号线接口预留
- 装配：舵机调试板回零位；舵机连接手指
- 接线：面包板 + ESP32；GND 与负极共地；信号线做好标签
- 测试：把机械结构信息、手指信号线位置、舵机零位告知 AI 辅助调试

## 安装包 Installers

- [install/灵巧手跟随-1.5.2-Mac.pkg](install/灵巧手跟随-1.5.2-Mac.pkg)：macOS 安装包
- Windows 安装包与第一期 Mac dmg 体积超过 GitHub 单文件限制，未入库，本地留存

## 已知限制 Limitations

- 舵机无角度反馈，界面数值为发送目标，非舵机实测位置
- 拇指未接入控制；弯曲端点脉宽仍需实机复核
- 未在 Windows 实机环境完成的项目已在测试记录中标注，模拟测试不等同于实机成功
