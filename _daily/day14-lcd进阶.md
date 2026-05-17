# Day14：LCD 显示进阶 — 字符串、图形、UI 布局

> 日期：2026-05-10
> 参考：[A] Ch13 §13.2 P103-111 | [C] §1.2.2、§2.1.4

---

## 学习目标

在 Day13 的 ST7735S 驱动基础上，实现字符串显示、基础图形绘制、简单的 UI 布局。

---

## 理论预习（必读，20 分钟）

### 1. LCD 显示原理：从像素到画面

你的板载 LCD 是 **ST7735S 驱动芯片** 控制的 80×160 像素彩屏。它的核心逻辑可以用一句话概括：

> LCD 内部有一块 **显存（GRAM, Graphics RAM）**，每个像素对应显存中的 2 个字节（16 位）。你通过 SPI 往显存写什么颜色值，屏幕上对应的像素就显示什么颜色。

```
你的代码 (draw_pixel) 
    → SPI 发送命令 + 颜色数据 
    → ST7735S 芯片接收 
    → 写入内部 GRAM 
    → 驱动 IC 自动扫描 GRAM 刷新屏幕
```

**关键理解：** 你不需要持续刷新屏幕。只要写入了 GRAM，芯片自己会持续显示，掉电才会丢失。

**前端类比：** 这就像操作 `<canvas>` 元素的像素缓冲区——你 fill 一个像素，浏览器自动渲染。但嵌入式 LCD 的"渲染"是硬件自己完成的，不消耗 CPU。

### 2. RGB565 颜色编码

每个像素 16 位（2 字节）的颜色值按 `RGB565` 格式编码：

```
位:    15 14 13 12 11 | 10 9 8 7 6 | 5 4 3 2 1 0
        R4 R3 R2 R1 R0 | G5 G4 G3 G2 G1 G0 | B4 B3 B2 B1 B0
        红色 5 位        绿色 6 位           蓝色 5 位
```

所以你的颜色常量是这样算的：
```python
# 红色: R=31(11111), G=0, B=0 → 0xF800
0xF800 = 0b11111_000000_00000
# 绿色: R=0, G=63(111111), B=0 → 0x07E0
0x07E0 = 0b00000_111111_00000
# 蓝色: R=0, G=0, B=31(11111) → 0x001F
0x001F = 0b00000_000000_11111
```

**前端类比：** CSS 中 `#FF0000` 是 24 位真彩色（每通道 8 位），而 RGB565 只有 16 位——绿色多了 1 位因为人眼对绿色最敏感。这就是为什么你定义的绿色值 `0x07E0` 看起来比红色更细腻。

**为什么传颜色时要拆成高低字节？**
```python
color = 0xF800         # 红色
high = color >> 8      # 0xF8（高 8 位）
low = color & 0xFF     # 0x00（低 8 位）
```
SPI 是 8 位一字节传输的，而颜色是 16 位的，必须拆成 2 个字节发送，ST7735S 再拼回去。

### 3. 字符显示原理：字库就是像素模板

`draw_char('A', x, y)` 的底层逻辑：

```
字库本质上是一个二维数组，每个字符用 16 行 × 8 列 的像素矩阵表示：

'A' 的字库数据: [0x00, 0x00, 0x00, 0xF8, 0x00, ...]
                              ↓
   列:  0  1  2  3  4  5  6  7
行0:  .  .  .  .  .  .  .  .    0x00 = 0000 0000
行1:  .  .  .  .  .  .  .  .    0x00
行2:  .  .  .  .  .  .  .  .    0x00
行3:  #  #  #  #  #  .  .  .    0xF8 = 1111 1000
行4:  .  .  .  .  .  .  .  .    0x00
...
```

你的代码中对每个字符做：
```python
c = ord(char) - 32           # 计算字符在字库中的偏移
d = font[c*16 : (c+1)*16]    # 取出该字符的 16 行数据
for row in range(16):        # 遍历 16 行
    b = d[row]               # 取当前行的 8 位掩码
    for col in range(8):     # 遍历 8 列
        if b & (0x80 >> col):   # 该位为 1 → 画前景色
            draw_pixel(x+col, y+row, color)
        else:                   # 该位为 0 → 画背景色
            draw_pixel(x+col, y+row, bg)
```

**ASCII 编码关系：** `ord('A')=65`，减去 32 得 33，所以 'A' 的字库数据在 font 数组的 `33×16` 到 `34×16` 位置（font 数组前 32 个字符是标点符号和空格）。

### 4. LCD 初始化序列的作用（回顾 Day13）

Day13 你成功跑通了初始化，但那一长串 `write_cmd` + `write_data` 是什么意思？

```
0x11 → 退出睡眠模式（LCD 刚上电处于低功耗状态）
0xB1~0xC5 → 伽马校正、电压设置（让颜色显示准确）
0x21 → BGR 模式（RGB 顺序反转——你之前颜色颠倒就是缺这步）
0x36 → 内存访问控制（扫描方向、RGB/BGR 顺序）
0x3A → 颜色格式设为 RGB565（16 位）
0x29 → 开启显示
```

每条命令都是和 ST7735S 寄存器打交道，配置它的工作模式。

**前端类比：** 就像 CSS reset 一样——在绘制任何内容之前，你必须先确保显示器处于已知的、正确的初始状态。

---

## 准备工作

- [ ] 开发板通过 USB_UART（下方接口）连接电脑
- [ ] Thonny 已打开，Shell 窗口能看到 `>>>` 提示符
- [ ] 确认板载 LCD 能正常点亮（复位后应该显示黑色）

如遇到 LCD 不亮：参考 [B] §2.4（字库问题）或检查 SPI 引脚接线

---

## 步骤 1：加载驱动并验证 LCD 基础功能（5 分钟）

复制 Day13 笔记中的 `ST7735S` 类代码到 Thonny，先运行清屏测试：

```python
from machine import Pin, SPI
import time

SCK_PIN = 12; MOSI_PIN = 11; MISO_PIN = 13
LCD_CS = 39; LCD_DC = 40; LCD_RST = 38; LCD_BL = 41

spi = SPI(2, baudrate=20000000, polarity=0, phase=0,
           sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN), miso=Pin(MISO_PIN))

# ---- 从 Day13 笔记复制 ST7735S 类到这里 ----

lcd = ST7735S(spi)
lcd.clear(lcd.RED)
time.sleep(1)
lcd.clear(lcd.BLUE)
time.sleep(1)
lcd.clear(lcd.BLACK)
print("✅ LCD 全屏测试通过")
```

**预期现象：** 屏幕依次显示红色 → 蓝色 → 黑色

❓ **如果卡住：**
- 全屏只有一部分显示 → set_window 偏移参数不对（你的板子是 x+26, y+1）
- 颜色不对 → 检查初始化中是否有 `0x21` 命令（BGR 模式）
- 屏幕不亮 → 背光引脚 IO41 是否有输出、SPI 频率调低到 10MHz

---

## 步骤 2：显示字符串 — 逐个字符测试（15 分钟）

你的 Day13 笔记里已经有 `draw_char` 和 `draw_string` 函数。先验证它能工作：

```python
lcd.clear(lcd.BLACK)

# 先显示单个字符 'A'（验证字符绘制基础）
lcd.draw_char(10, 20, 'A', lcd.WHITE, lcd.BLACK)

# 再显示字符串
lcd.draw_string(10, 40, "Hello ESP32!", lcd.GREEN, lcd.BLACK)
lcd.draw_string(10, 60, "Day14 LCD", lcd.YELLOW, lcd.BLACK)
lcd.draw_string(10, 80, "ABCDEFG", lcd.RED, lcd.BLACK)

print("✅ 字符串显示测试完成")
```

**预期现象：** 屏幕显示白色 'A'、绿色 "Hello ESP32!"、黄色 "Day14 LCD"、红色 "ABCDEFG"

❓ **如果卡住：**
- 字符全是乱码 → 字库数据 font 数组是否完整（你的笔记中 font 是 16x8 像素的 ASCII 字库）
- 字符显示位置不对 → `draw_char` 中 x/y 坐标是否超出屏幕范围（80x160）
- 只有部分字符能显示 → 字库可能只收录了部分 ASCII 字符（看 font 数组中 `ord(char)-32` 是否越界）
- 字符背景不对 → `draw_pixel` 中 color 和 bg 参数的传递顺序

---

## 步骤 3：显示数字和时间格式（15 分钟）

嵌入式 UI 中经常需要显示数字。framebuf 8x8 字体每行高 8px，行距 14px 比较舒适（8+6 间隔）。

```python
def draw_number(lcd, x, y, num, color, bg, digits=2):
    """显示数字，自动补零。digits=2 时 5→'05'"""
    s = str(num).zfill(digits)
    lcd.draw_string_fb(x, y, s, color, bg)

def draw_time(lcd, x, y, hour, minute, second, color, bg):
    """显示 HH:MM:SS 格式时间"""
    t = f"{str(hour).zfill(2)}:{str(minute).zfill(2)}:{str(second).zfill(2)}"
    lcd.draw_string_fb(x, y, t, color, bg)

# 测试（注意：8 个数字 = 8 字符 × 8px = 64px，宽度充裕）
lcd.clear(lcd.BLACK)
draw_number(lcd, 0, 0, 7, lcd.GREEN, lcd.BLACK, digits=2)       # "07"
draw_number(lcd, 20, 0, 42, lcd.GREEN, lcd.BLACK, digits=2)     # "42"
draw_time(lcd, 0, 16, 14, 30, 5, lcd.YELLOW, lcd.BLACK)          # "14:30:05"
draw_time(lcd, 0, 32, 23, 59, 59, lcd.RED, lcd.BLACK)            # "23:59:59"
print("✅ 数字显示测试完成")
```

**预期现象：** 屏幕显示 "07" "42" "14:30:05"

---

## 步骤 4：绘制图形 — 矩形、线条（15 分钟）

你的 `draw_rect` 已经能画填充矩形。加一个画空心矩形的函数：

```python
def draw_rect_frame(lcd, x, y, w, h, color):
    """画空心矩形（边框）"""
    # 上边
    for i in range(w):
        lcd.draw_pixel(x+i, y, color)
    # 下边
    for i in range(w):
        lcd.draw_pixel(x+i, y+h-1, color)
    # 左边
    for i in range(h):
        lcd.draw_pixel(x, y+i, color)
    # 右边
    for i in range(h):
        lcd.draw_pixel(x+w-1, y+i, color)

def draw_line(lcd, x0, y0, x1, y1, color):
    """画直线（Bresenham 算法简化版）"""
    dx = abs(x1 - x0)
    dy = abs(y1 - y0)
    sx = 1 if x0 < x1 else -1
    sy = 1 if y0 < y1 else -1
    err = dx - dy
    while True:
        lcd.draw_pixel(x0, y0, color)
        if x0 == x1 and y0 == y1:
            break
        e2 = err * 2
        if e2 > -dy:
            err -= dy
            x0 += sx
        if e2 < dx:
            err += dx
            y0 += sy

# 测试
lcd.clear(lcd.BLACK)

# 空心边框（四周）
draw_rect_frame(lcd, 2, 2, 76, 156, lcd.WHITE)

# 分隔线
draw_line(lcd, 2, 40, 77, 40, lcd.WHITE)
draw_line(lcd, 2, 80, 77, 80, lcd.WHITE)

# 填充矩形（色块）
lcd.draw_rect(5, 44, 20, 30, lcd.RED)
lcd.draw_rect(30, 44, 20, 30, lcd.GREEN)
lcd.draw_rect(55, 44, 20, 30, lcd.BLUE)

# 标签（屏幕宽 80px，"RGB" 3字符=24px，居中放）
lcd.draw_string_fb(28, 84, "RGB", lcd.WHITE, lcd.BLACK)
print("✅ 图形绘制测试完成")
```

**预期现象：** 屏幕显示一个白色边框，三条分隔线，三个色块，底部有文字标签

---

## 步骤 5：搭建简单 UI 布局（最终任务，20 分钟）

把今天学的综合起来，搭建一个"系统状态"UI。

```python
def draw_label_value(lcd, x, y, label, value, label_color, value_color, bg):
    """画"标签: 数值"一行"""
    lcd.draw_string_fb(x, y, label, label_color, bg)
    lcd.draw_string_fb(x + len(label) * 8 + 4, y, value, value_color, bg)

def draw_status_ui(lcd):
    """系统状态界面"""
    lcd.clear(lcd.BLACK)

    # 标题栏（顶部蓝色背景）
    lcd.draw_rect(0, 0, 80, 12, lcd.BLUE)
    lcd.draw_string_fb(4, 2, "SYS STATUS", lcd.WHITE, lcd.BLUE)

    # 分隔线
    draw_line(lcd, 0, 12, 79, 12, lcd.WHITE)

    # 信息行（framebuf 8px 字体，行距 14px）
    draw_label_value(lcd, 4, 18, "CPU:", "240MHz", lcd.YELLOW, lcd.GREEN, lcd.BLACK)
    draw_label_value(lcd, 4, 32, "TMP:", "52C", lcd.YELLOW, lcd.GREEN, lcd.BLACK)
    draw_label_value(lcd, 4, 46, "RAM:", "183KB", lcd.YELLOW, lcd.GREEN, lcd.BLACK)
    draw_label_value(lcd, 4, 60, "WIFI:", "CONN", lcd.YELLOW, lcd.GREEN, lcd.BLACK)

    # 底部状态指示器（红绿小方块）
    for i in range(5):
        color = lcd.GREEN if i % 2 == 0 else lcd.RED
        lcd.draw_rect(4 + i * 16, 128, 12, 12, color)

    # 版本号
    lcd.draw_string_fb(4, 148, "v1.0 OK", lcd.WHITE, lcd.BLACK)

# 运行
draw_status_ui(lcd)
print("✅ UI 布局测试完成")
```

**预期现象：** 一个完整的系统状态界面，顶部蓝色标题栏，4 行状态信息，底部 5 个指示灯和版本号

---

## 今天完成的标志

- [ ] 步骤 1：LCD 全屏颜色测试通过
- [ ] 步骤 2：字符串能正确显示
- [ ] 步骤 3：数字和时间格式显示正常
- [ ] 步骤 4：矩形边框和线条绘制成功
- [ ] 步骤 5：UI 布局界面完整显示

---

## 避坑清单（今天新增）

- ❌ **不要直接传 `int` 给 `draw_pixel` 颜色参数**：需要拆分为高字节和低字节（`color >> 8`, `color & 0xFF`）
- ❌ **不要超出屏幕范围**：x 0-79，y 0-159，超出部分不显示但不报错
- ❌ **draw_char 的字符编码**：`ord('A') - 32` 定位字库，确保 font 数组足够大（至少 95 个字符对应 ASCII 32-126）
- ✅ **显示数字用 zfill 补零**：`str(5).zfill(2)` → `"05"`，比手动判断更简洁

---

## 如果今天卡住了

| 现象 | 最可能原因 | 排查 |
|------|-----------|------|
| 全屏不亮 | BL 背光引脚没拉高 | 检查 `bl.value(1)` 是否执行 |
| 全屏偏色 | BGR/RGB 模式反了 | 初始化注释掉 `0x21` 命令试试 |
| 字符不对 | 字库 font 数据不完整 | 确认 font 数组覆盖了 ASCII 32-126 |
| 部分显示 | set_window 偏移参数不对 | 调试 x+26, y+1 这两个偏移值 |
| 屏幕闪烁 | SPI 频率过高或电源不稳 | 降低 baudrate 到 10MHz，或插两个 USB 口供电 |

> 提示：建议插两个 USB 口供电（[C] §2.2 第1条），LCD + 多个外设同时工作时电流较大
