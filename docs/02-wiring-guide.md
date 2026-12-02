# 接线教程 Wiring Guide

> 舵机独立供电，与 ESP32 共地；接线前先确认电源电压，避免烧坏舵机。

## 步骤 Steps

1. **电源就位**：直流稳压电源接好市电，输出红线（正）与黑线（负）引出。

![电源就位](../images/wiring/wiring-01.jpeg)

2. **调压**：将输出调至约 5.09 V / 1.00 A，再接负载。

![调压](../images/wiring/wiring-02.jpeg)

3. **鳄鱼夹线**：红线为正、黑线为负。

![鳄鱼夹线](../images/wiring/wiring-03.jpeg)

4. **接入面包板**：鳄鱼夹夹到面包板母线对应插孔。

![接面包板](../images/wiring/wiring-04.jpeg)

5. **主控上架**：ESP32 开发板插在面包板上。

![ESP32 上架](../images/wiring/wiring-05.jpeg)

6. **确认 GND**：注意 ESP32 上 GND 引脚的位置，电源地必须与主控地相连。

![注意 GND 位置](../images/wiring/wiring-06.jpeg)

7. **舵机线序**：红正（VCC）、黑负（GND）、黄线为信号线。

![舵机线序](../images/wiring/wiring-07.jpeg)

8. **舵机三线**：另一端接杜邦头，便于插入面包板。

![舵机三线](../images/wiring/wiring-08.jpeg)

9. **共地连接**：电源负极与 ESP32 GND 连通，正极接到舵机供电母线。

![共地](../images/wiring/wiring-09.jpeg)

10. **信号线**：单指测试时黄线接 GPIO13；四指正式接线为食指 GPIO25、中指 GPIO26、无名指 GPIO27、小拇指 GPIO14。

![信号线接 GPIO13](../images/wiring/wiring-10.jpeg)

## 接线核对清单 Checklist

- [ ] 电源电压约 5 V，电流上限 1 A 左右
- [ ] 舵机 VCC / GND 与电源正负极一致，无反接
- [ ] 舵机地与 ESP32 GND 共地
- [ ] 信号线接到对应 GPIO
- [ ] 上电前再次核对线序，确认无误后再通电
