# Day15：RTC 实时时钟 + LCD 时钟显示

> 日期：2026-05-10
> 参考：[A] Ch14 P115-117 | [C] §1.2.1

---

## 学习目标

掌握 ESP32-S3 的 RTC（实时时钟）模块，结合 Day14 的 LCD 显示能力，实现一个持续走时的数字时钟。

---

## 理论预习（必读，20 分钟）

### 1. 什么是 RTC？

RTC（Real-Time Clock）是一个**独立运行的时钟模块**，它的核心特点是：

> RTC 有自己独立的供电域（VDD_RTC），即使 ESP32-S3 主 CPU 进入深度睡眠或软复位，RTC 依然在走时。只有**完全断电**（拔掉 USB 线）才会停止。

```
主 CPU 区域（掉电丢失）
    ├── GPIO、SPI、Timer、PWM …（你之前学的所有外设）
    └── 软复位 / 深度睡眠 → 全部停止

RTC 供电域（独立后备供电保证不断电）
    ├── RTC 定时器（一直走时）
    ├── RTC 低速存储器 8KB（掉电不丢）★
    └── 仅完全断电才停止
```

**前端类比：** RTC 就像是浏览器的 `Date.now()` ——系统级别的时钟源，但比 JS Date 更底层：Date 依赖操作系统时钟，而 RTC 是硬件自己维护的时钟。

**与 Timer 的区别（关键！）：**

| 特性 | Timer（Day11 学的） | RTC |
|------|-------------------|-----|
| 用途 | 定时触发回调（"过 500ms 做某事"） | 记录真实时间（"现在是 14:30:05"） |
| 精度 | 微秒级 | 秒级 |
| 掉电 | 停止 | 继续走（后备供电域） |
| 返回值 | 无（只触发回调） | 时间元组 |
| 类比 | `setTimeout(fn, 500)` | `new Date()` |

### 2. RTC 时间元组格式

MicroPython 的 RTC 使用 **8 元组** 表示时间：

```python
(year, month, day, weekday, hour, minute, second, microsecond)
#  年     月     日    星期     时     分      秒      微秒
# 2026,    5,    10,     6,    14,    30,      5,       0
```

**每个字段的取值范围：**

| 索引 | 字段 | 范围 | 说明 |
|------|------|------|------|
| 0 | year | 2000-2099 | 年份 |
| 1 | month | 1-12 | 月份 |
| 2 | day | 1-31 | 日期 |
| 3 | weekday | 0-6 | 星期（0=周一，1=周二…6=周日） |
| 4 | hour | 0-23 | 小时 |
| 5 | minute | 0-59 | 分钟 |
| 6 | second | 0-59 | 秒 |
| 7 | microsecond | 0-999999 | 微秒（通常设为 0） |

**星期几可以传 0**，RTC 会自动计算正确的星期值。但写对了更好。

### 3. RTC 类 API（核心方法只有 2 个）

```python
from machine import RTC

rtc = RTC()

# 设置时间
rtc.datetime((2026, 5, 10, 6, 14, 30, 5, 0))
#             年   月  日 星期 时  分  秒 微秒

# 读取时间 → 返回同样的 8 元组
dt = rtc.datetime()
# dt = (2026, 5, 10, 6, 14, 30, 6, 0)

year, month, day, wd, hour, minute, sec, us = dt
```

**关键理解：**
- `datetime()` 不带参数 = 读取当前时间
- `datetime(tuple)` 带元组参数 = 设置时间
- 设置一次后，RTC 自动走时，不需要循环设置
- **软复位（Ctrl+D）不会丢失时间，硬断电才会**

### 4. RTC 后备供电区域（了解即可）

ESP32-S3 芯片内部有一个 **RTC 供电域**，它包含：
- RTC 定时器（走时）
- **8KB RTC 低速存储器**（你的程序可以在这里存数据，深度睡眠后不丢失）

你的开发板上有一个 **VBAT 引脚**，如果接上外部电池（如纽扣电池），即使拔掉 USB，RTC 也会继续走时。

**前端类比：** 这就像浏览器的 `localStorage`——数据在页面刷新（软复位）后还在，但清空浏览器缓存（硬断电）就没了。RTC 存储器 + 后备电池 = 加了持久化的 localStorage。

### 5. 低功耗模式简介（今天了解，不深入）

ESP32-S3 支持多种低功耗模式：

| 模式 | 功耗 | 唤醒方式 | RTC 走时？ |
|------|------|---------|-----------|
| Active（正常） | ~20-50mA | - | ✅ |
| Modem Sleep | ~10mA | WiFi/BLE 自动 | ✅ |
| Light Sleep | ~1mA | 定时器/GPIO 唤醒 | ✅ |
| Deep Sleep | ~10μA | 定时器/GPIO 唤醒 | ✅ |

**今天的关键认知：** 即使是 Deep Sleep（最深睡眠），RTC 定时器仍然在走时！这就是为什么 RTC 能实现"定时唤醒"功能。

---

## 准备工作

- [ ] 开发板通过 USB_UART（下方接口）连接电脑
- [ ] Thonny 已打开，Shell 窗口能看到 `>>>` 提示符
- [ ] Day14 的 LCD 驱动代码在手边（ST7735S 类 + framebuf 字符串绘制函数）

---

## 步骤 1：RTC 基础 — 设置时间 + 每秒读取打印（10 分钟）

先在 REPL 中直接测试 RTC，不涉及 LCD：

```python
from machine import RTC
import time

rtc = RTC()

# 设置初始时间：2026-05-10 14:30:00 周日
rtc.datetime((2026, 5, 10, 6, 14, 30, 0, 0))
#             年   月  日  星期 时  分  秒 微秒

print("RTC 已设置！开始读取...")

# 每秒读取并打印（按 Ctrl+C 停止）
while True:
    dt = rtc.datetime()
    # dt = (year, month, day, weekday, hour, minute, second, us)
    hour = dt[4]
    minute = dt[5]
    sec = dt[6]
    
    # 手动补零（MicroPython 不支持 zfill）
    def pad(n):
        return "0" + str(n) if n < 10 else str(n)
    
    print(f"{pad(hour)}:{pad(minute)}:{pad(sec)}")
    time.sleep(1)
```

**预期现象：**
```
14:30:00
14:30:01
14:30:02
14:30:03
...
```

**验证要求：** 观察 10 秒以上，确认秒数连续递增、进位正常（59→00）。

❓ **如果卡住：**
- `RTC' object has no attribute 'datetime'` → 固件版本问题，尝试 `rtc.datetime()` 不带参数看返回值
- 时间不递增 → 检查是否在循环外调用了 `rtc.datetime()` 设置（只设置一次即可）

---

## 步骤 2：用 REPL 验证 RTC 的"软复位不丢失"特性（5 分钟）

这是理解 RTC 本质的关键实验：

```
# 1. 先设置时间并确认走时
>>> rtc.datetime((2026, 5, 10, 6, 14, 30, 0, 0))
>>> rtc.datetime()  # 记下当前时间
(2026, 5, 10, 6, 14, 30, 45, 0)

# 2. 按 Ctrl+D 软复位
>>> # 开发板重启...

# 3. 再次读取 RTC
>>> from machine import RTC
>>> rtc = RTC()
>>> rtc.datetime()
(2026, 5, 10, 6, 14, 31, 52, 0)  # ← 时间继续走！没有回到 14:30:00
```

**核心理解：** Ctrl+D 是软复位，RTC 供电域没有断电，所以时间保持。**按下 RST 按键也是软复位**，RTC 时间同样不会丢失。只有拔掉 USB 线（完全断电），RTC 才会重置。

---

## 步骤 3：LCD 实时数字时钟（核心任务，20 分钟）

把 RTC 时间显示到 LCD 上，做一个真正的数字时钟。

```python
from machine import Pin, SPI, RTC
import time

# ========== 第一步：初始化 SPI 和 LCD（复用 Day14 代码）==========
SCK_PIN = 12; MOSI_PIN = 11; MISO_PIN = 13
LCD_CS = 39; LCD_DC = 40; LCD_RST = 38; LCD_BL = 41

spi = SPI(2, baudrate=20000000, polarity=0, phase=0,
           sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN), miso=Pin(MISO_PIN))

# ---- 从 Day14 笔记复制 ST7735S 类到这里 ----
# （包含 __init__、write_cmd、write_data、set_window、draw_pixel、
#   clear、draw_rect、draw_string_fb 等方法）

lcd = ST7735S(spi)
lcd.clear(lcd.BLACK)
print("✅ LCD 已就绪")

# ========== 第二步：初始化 RTC ==========
rtc = RTC()

# RST 按键会清空 RTC（本板实测），必须判断是否需要重设
# 年份 2000 是 ESP32 RTC 的硬件默认值，不是猜测，稳定可靠
dt = rtc.datetime()
if dt[0] == 2000:
    rtc.datetime((2026, 5, 10, 6, 14, 30, 0, 0))
    print("RTC 已复位（年份=2000），重新初始化")

# 正常情况：年份 > 2000 → 不干预，RTC 自己走时

# ========== 第三步：辅助函数 ==========
def pad(n, digits=2):
    """手动补零，替代 zfill"""
    if digits == 2:
        return "0" + str(n) if n < 10 else str(n)
    return str(n)

import framebuf

weekdays = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]

# CS/DC 引脚对象（SPI 批量写入时需要手动控制）
cs_pin = Pin(LCD_CS, Pin.OUT)
dc_pin = Pin(LCD_DC, Pin.OUT)

def draw_static_ui():
    """只画一次：标题栏（不会每秒变化）"""
    lcd.draw_rect(0, 0, 80, 12, lcd.BLUE)
    lcd.draw_string_fb(18, 2, "DIGITAL CLOCK", lcd.WHITE, lcd.BLUE)

def draw_date():
    """画日期行 + 星期（只在跨天时通过 framebuf 写入）
    屏幕 80px 宽，"YYYY-MM-DD"=10字符×8px=80px，刚好满屏，从 x=0 开始"""
    dt = rtc.datetime()
    date_str = f"{dt[0]}-{pad(dt[1])}-{pad(dt[2])}"
    wd_str = weekdays[dt[3]]

    # 日期区域：80×8（满屏宽，10 字符刚好放得下）
    buf = bytearray(80 * 8 * 2)
    fb = framebuf.FrameBuffer(buf, 80, 8, framebuf.RGB565)
    fb.fill(swap_rb(0x0000))         # BLACK（对称值，但统一用 swap_rb）
    fb.text(date_str, 0, 0, swap_rb(0xFFE0))  # YELLOW → BGR 后仍显黄色
    lcd.set_window(0, 60, 79, 67)
    lcd.write_cmd(0x2C)
    dc_pin.value(1); cs_pin.value(0)
    spi.write(buf)
    cs_pin.value(1)

    # 星期区域：24×8
    buf2 = bytearray(24 * 8 * 2)
    fb2 = framebuf.FrameBuffer(buf2, 24, 8, framebuf.RGB565)
    fb2.fill(swap_rb(0x0000))
    fb2.text(wd_str, 0, 0, swap_rb(0xFFFF))  # WHITE
    lcd.set_window(20, 80, 43, 87)
    lcd.write_cmd(0x2C)
    dc_pin.value(1); cs_pin.value(0)
    spi.write(buf2)
    cs_pin.value(1)

def swap_rb(c):
    """RGB565 → BGR565（framebuf 直接 SPI 写入时需要，因为 LCD 工作在 BGR 模式）"""
    return ((c & 0xF800) >> 11) | (c & 0x07E0) | ((c & 0x001F) << 11)

def draw_time_fast(hour, minute, second):
    """⚠️ 关键优化：framebuf 内存渲染 + 一次 SPI 批量写入

    之前：draw_rect(擦除) + draw_string_fb(逐像素) → 512+ set_window 调用 → ~1 秒
    现在：framebuf RAM 渲染 → 1 次 set_window + spi.write(buf) → ~2 毫秒
    """
    time_str = f"{pad(hour)}:{pad(minute)}:{pad(second)}"
    w, h = 64, 8  # 8 字符 × 8px

    # 在 RAM 中渲染整个时间字符串
    buf = bytearray(w * h * 2)  # RGB565: 每像素 2 字节
    fb = framebuf.FrameBuffer(buf, w, h, framebuf.RGB565)
    fb.fill(swap_rb(0x0000))                        # BLACK 背景
    fb.text(time_str, 0, 0, swap_rb(0x07E0))       # GREEN

    # 一次 SPI 批量写入：set_window → 0x2C → 写 buf
    lcd.set_window(8, 40, 8 + w - 1, 40 + h - 1)
    lcd.write_cmd(0x2C)
    dc_pin.value(1)    # 数据模式
    cs_pin.value(0)    # 片选拉低（选中 LCD）
    spi.write(buf)     # ⚡ 1024 字节一次写入
    cs_pin.value(1)    # 片选拉高（释放总线）

# ========== 第四步：先画静态 UI，再主循环 ==========
draw_static_ui()
last_day = -1

print("数字时钟已启动，按 Ctrl+C 停止")
while True:
    dt = rtc.datetime()
    hour, minute, second = dt[4], dt[5], dt[6]

    draw_time_fast(hour, minute, second)  # ⚡ ~2ms

    if dt[2] != last_day:
        draw_date()
        last_day = dt[2]

    time.sleep(1)
```

**预期现象：** LCD 显示蓝色标题栏 + 绿色大字体时间 + 黄色日期 + 白色星期，每秒刷新。

**验证要求：**
- 秒数每 1 秒变化
- 进位正常（14:30:59 → 14:31:00）
- 屏幕刷新无闪烁（ST7735S 逐点写入有轻微闪烁属正常）

---

## 步骤 4：RTC 复位验证实验（5 分钟）

1. 让上面的数字时钟程序跑起来
2. 按下开发板的 **RST 按键**（复位）
3. 观察 LCD：RST 触发芯片级复位，**RTC 域被清零**，年份变回 2000
4. 代码检测到年份 2000 → 自动重设为 `14:30:00`
5. **Ctrl+D 软复位**则可以保留 RTC（已验证）

**ESP32-S3 复位等级（硬件实测结论）：**

| 复位方式 | 等级 | RTC 时间保留 | RTC 存储器 |
|---------|------|:----:|:----:|
| Ctrl+D 软复位 | 软件复位 | ✅ | ✅ |
| 看门狗复位 | 内核复位 | ❌（实测本板清零） | ❌（实测本板清空） |
| **RST 按键** | **芯片复位** | **❌** | **❌** |
| 拔 USB 线 | 上电复位 | ❌ | ❌ |

**为什么年份 2000 判断是可靠的：** ESP32-S3 的 RTC 上电默认年份是 2000（硬件出厂值），用 `dt[0] == 2000` 判断是否需要初始化是稳定可靠的。参考 ESP32-S3 技术参考手册 RTC 章节。

---

## 步骤 5（选做）：闹钟功能

### 设置闹钟时间

闹钟时间通过 REPL 手动设置，不需要改代码：

```python
# 在 REPL 中设置（main.py 运行前或 Ctrl+C 暂停后）：
>>> import machine
>>> rtc = machine.RTC()
>>> # 闹钟时间存到 RTC 存储器（2 字节，够存"分钟数"）
>>> # 格式：hour * 60 + minute，例如 14:31 = 14*60+31 = 871
>>> rtc.memory(bytes([14, 31]))  # [闹钟时, 闹钟分]
```

### 闹钟代码（追加到步骤 3 主循环中）

在步骤 3 完整代码的 **主循环之前** 添加：

```python
# ========== 闹钟模块 ==========
from machine import Pin
led = Pin(1, Pin.OUT, value=1)   # 板载 LED 初始灭
alarm_triggered = False          # 防止重复触发

def get_alarm():
    """从 RTC 存储器读取闹钟时间 [hour, minute]"""
    mem = rtc.memory()
    return mem[0], mem[1]  # (时, 分)

def check_alarm(hour, minute, second):
    global alarm_triggered
    try:
        ah, am = get_alarm()
    except:
        return  # RTC memory 未设置或无效，跳过
    if hour == ah and minute == am and second == 0:
        if not alarm_triggered:
            alarm_triggered = True
            for i in range(5):
                led.value(0)
                time.sleep(0.3)
                led.value(1)
                time.sleep(0.3)
    elif second != 0:
        alarm_triggered = False  # 过了第 0 秒，允许下一分钟再次触发
```

然后在已有主循环的 `while True` 中，**已有代码不变**，只加一行：

```python
while True:
    dt = rtc.datetime()
    hour, minute, second = dt[4], dt[5], dt[6]

    draw_time_fast(hour, minute, second)

    if dt[2] != last_day:
        draw_date()
        last_day = dt[2]

    check_alarm(hour, minute, second)   # ← 只加这一行
    time.sleep(1)
```

### 完整流程

```
1. REPL: rtc.memory(bytes([14, 31]))   → 设闹钟 14:31
2. 运行 main.py
3. 当时钟走到 14:31:00 → LED 闪 5 次
4. 下一天 14:31 同样触发（闹钟不会丢失，存在 RTC 存储里）
```

> **注意：** RTC memory 在 RST / 断电后会清空，闹钟设置也会丢失，需要重新在 REPL 设。

---

## 今天完成的标志

- [ ] 步骤 1：REPL 中 RTC 设置 + 每秒打印通过
- [ ] 步骤 2：软复位验证 RTC 时间不丢失
- [ ] 步骤 3：LCD 数字时钟正常运行（时分秒正确）
- [ ] 步骤 4：RST 复位后时间连续（不回到初始值）
- [ ] (选做) 步骤 5：闹钟功能测试通过

---

## 核心 API 速记

```python
from machine import RTC

rtc = RTC()

# 设置时间（年,月,日,星期,时,分,秒,微秒）
rtc.datetime((2026, 5, 10, 6, 14, 30, 0, 0))

# 读取时间 → 返回 8 元组
dt = rtc.datetime()
# (2026, 5, 10, 6, 14, 30, 5, 0)

# 解包
year, month, day, wd, hour, minute, sec, us = dt
```

---

## 避坑清单（今天新增）

- ❌ **不要在每帧用 `lcd.clear()` 清全屏**：80×160=12800 像素通过 SPI 传输耗时远超 1 秒，导致秒数 3-4 秒才更新一次。正确做法：静态元素画一次，每秒只用 `draw_rect` 擦除时间字符串那 64×8=512 像素，再画新时间。
- ❌ **RTC 没有 `sleep` 功能**：RTC 只记录时间，不能替代 `time.sleep()`。让程序每秒刷新，用 `time.sleep(1)`。
- ❌ **时间元组索引容易搞混**：建议用解包 `year, month, day, wd, h, m, s, us = dt` 而不是 `dt[4]` 这种魔数索引。
- ❌ **不要每帧都设置 RTC**：`rtc.datetime(tuple)` 是设置时间，只在初始化时调用一次。读取用无参的 `rtc.datetime()`。
- ❌ **MicroPython 不支持 `str.zfill()`**：继续用 Day14 的 `pad()` 函数补零。
- ✅ **RTC 走时精度**：ESP32-S3 的 RTC 使用内部 32kHz RC 振荡器，每天可能偏差几秒到几十秒。需要精确时间可以后期用 NTP 网络校时（Day32 会做）。
- ✅ **如果完全断电后需要重新设置时间**：拔掉 USB 后 RTC 会重置。重新上电后需要再次调用 `rtc.datetime()` 设置时间。

---

## 如果今天卡住了

| 现象 | 最可能原因 | 排查 |
|------|-----------|------|
| RTC 时间不递增 | 在循环内反复设置时间 | 检查 `rtc.datetime(tuple)` 是否在 `while True` 里 |
| 软复位后时间回到初始值 | 在 `main.py` 中每次启动都设置时间 | 正常行为——如果每处断电后重新上电，RTC 会归零，`main.py` 重新设置是必须的 |
| LCD 时钟闪烁严重 | 每次刷新 `clear()` 导致全屏重绘 | 优化方案：只擦除/重绘秒数字部分，但这超出今天范围，暂不处理 |
| LCD 不显示 | SPI 未初始化或 LCD 未正确接线 | 先回到 Day14 步骤 1 验证 LCD 基础功能 |
| 星期显示不对 | weekday 计算偏差 | weekday 可以传 0（自动计算），也可以手动算（2026-05-10 是周日 → 6） |
| `pad()` 函数报错 | 忘记定义函数 | 确保 `pad()` 在主循环之前定义 |

---

## 学习要点回顾（学完后自我检查）

1. RTC 和 Timer 的区别是什么？（一个记录时间，一个定时触发回调）
2. RTC 时间元组有几个字段？分别是什么？（8 个：年/月/日/星期/时/分/秒/微秒）
3. 软复位会丢失 RTC 时间吗？（不会，RTC 独立供电域）
4. 什么情况下 RTC 会重置？（完全断电：拔掉 USB 线或 VBAT 后备电池耗尽）
5. 如何把 RTC 时间显示到 LCD 上？（读取 `rtc.datetime()` → 解包 → 格式化字符串 → `draw_string_fb()`）

---

> **今日小结：** RTC 是嵌入式系统的"手表"，它独立于 CPU 运行，给你提供真实的时间信息。今天你把 RTC 和 LCD 结合，做出了第一个有实用价值的嵌入式应用——数字时钟。这为后面的定时任务、日志时间戳、NTP 网络校时打下了基础。
>
> **明天预告（Day16）：** 看门狗 WDT — 让系统在卡死时自动重启，提高稳定性。
