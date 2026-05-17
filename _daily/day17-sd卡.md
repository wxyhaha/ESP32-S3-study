# Day17：SD 卡文件读写 + 数据持久化

> **日期：** 2026-05-12
> **核心学习：** SPI 总线复用 + SD 卡挂载 + 文件读写 + 目录操作

---

## 今日内容概览

| 项目 | 内容 |
|------|------|
| **核心学习** | SPI 总线复用（LCD + TF 卡共用 SPI2）、`machine.SDCard` 挂载、`uos` 文件系统操作 |
| **实操任务** | ①挂载 SD 卡，创建写入文件；②读取内容打印到串口和 LCD；③目录遍历、文件删除 |
| **理论补充** | FAT 文件系统基础、SPI 片选切换逻辑、TF 卡硬件原理图 |
| **硬件引脚** | TF_CS = GPIO2（与 LCD 的 CS=GPIO39 不同，共用 SCK/MOSI/MISO） |

---

## 一、硬件：SD 卡 / TF 卡接口

### 1.1 TF 卡和 LCD 共用 SPI2 总线

你的板子上，**TF 卡和 LCD 挂在同一组 SPI 总线（SPI2）上**：

| 信号 | GPIO | 连接设备 |
|------|------|---------|
| SCK | GPIO12 | LCD + TF 卡（共用） |
| MOSI | GPIO11 | LCD + TF 卡（共用） |
| MISO | GPIO13 | LCD + TF 卡（共用） |
| CS_LCD | GPIO39 | 仅 LCD |
| **CS_TF** | **GPIO2** | **仅 TF 卡** |

**核心原理：通过 CS 片选引脚切换设备**

- 同一时间**只能访问一个设备**
- 访问 LCD 时：`CS_LCD=0, CS_TF=1` → LCD 响应，TF 卡忽略
- 访问 TF 卡时：`CS_LCD=1, CS_TF=0` → TF 卡响应，LCD 忽略
- 不访问时：两个 CS 都拉高（`value=1`），设备都不选中

> **前端类比：** 多个后端服务共用一个 API 网关，通过不同的路由路径分发请求。CS 片选 = 路由路径。

### 1.2 TF 卡引脚定义（SPI 模式）

TF 卡在 SPI 模式下只需 6 根线：

| TF 卡引脚 | 功能 | 接 ESP32 |
|-----------|------|---------|
| CS | 片选 | GPIO2 |
| SCK | 时钟 | GPIO12 |
| MOSI | 主机输出 | GPIO11 |
| MISO | 主机输入 | GPIO13 |
| VCC | 电源 3.3V | 3.3V |
| GND | 地 | GND |

> 你的板载 TF 卡槽已经接好，**不需要额外接线**。

---

## 二、文件系统与 `uos` 模块

### 2.1 FAT 文件系统基础

SD 卡出厂通常格式化为 **FAT32** 文件系统：
- FAT = File Allocation Table（文件分配表）
- 优点是兼容性好（Windows/Mac/Linux/嵌入式都支持）
- MicroPython 的 `SDCard` 驱动会自动检测并挂载 FAT 文件系统

### 2.2 `uos` 模块核心 API

`uos` 是 MicroPython 的**操作系统接口模块**，提供文件和目录操作：

| 函数 | 作用 | 类似前端 |
|------|------|---------|
| `uos.mount(fs, mount_point)` | 挂载存储设备到路径 | `mount /dev/sda1 /mnt` |
| `uos.umount(mount_point)` | 卸载存储设备 | — |
| `uos.listdir(path)` | 列出目录下的文件/子目录 | `fs.readdirSync()` |
| `uos.getcwd()` | 获取当前工作目录 | `process.cwd()` |
| `uos.chdir(path)` | 改变当前工作目录 | `process.chdir()` |
| `uos.mkdir(path)` | 创建目录 | `fs.mkdirSync()` |
| `uos.remove(path)` | 删除文件 | `fs.unlinkSync()` |
| `uos.rmdir(path)` | 删除空目录 | `fs.rmdirSync()` |
| `uos.rename(old, new)` | 重命名文件/目录 | `fs.renameSync()` |
| `uos.stat(path)` | 获取文件/目录信息 | `fs.statSync()` |

### 2.3 Python 内置文件操作

挂载后，SD 卡上的文件可以用标准 Python 文件 API 操作：

| 操作 | 代码 | 模式 |
|------|------|------|
| 打开文件 | `f = open(path, mode)` | `'r'` 读 / `'w'` 写 / `'a'` 追加 |
| 写入 | `f.write(content)` | — |
| 读取全部 | `content = f.read()` | — |
| 按行读取 | `for line in f:` | — |
| 关闭 | `f.close()` | **必须关闭！** |
| 推荐写法 | `with open(...) as f:` | 自动关闭 |

**文件打开模式：**

| 模式 | 说明 | 文件不存在时 |
|------|------|------------|
| `'r'` | 只读（默认） | 报错 |
| `'w'` | 写入（清空原内容） | 新建 |
| `'a'` | 追加 | 新建 |
| `'r+'` | 读写 | 报错 |
| `'w+'` | 读写（清空原内容） | 新建 |

> **⚠️ 重要：** MicroPython 的 `open()` 是内置函数（不是 `uos` 的），与 PC 端 Python 用法一致。

---

## 三、实操：SD 卡读写的完整流程

### 3.1 第一步：初始化 SPI + 挂载 SD 卡

```Python
from machine import Pin, SPI, SDCard
import uos
import time

# ================= 引脚定义 =================
# SPI2 总线引脚（和 LCD 共用）
SCK_PIN = 12
MOSI_PIN = 11
MISO_PIN = 13

# TF 卡片选（和 LCD 的 CS=39 不同）
TF_CS = 2

# LCD 片选（用于切换时取消选中 LCD）
LCD_CS = 39

# ================= 初始化 SPI2 =================
spi = SPI(
    2,
    baudrate=20000000,      # SD 卡推荐 20MHz（比 LCD 低）
    polarity=0,
    phase=0,
    sck=Pin(SCK_PIN, Pin.OUT),
    mosi=Pin(MOSI_PIN, Pin.OUT),
    miso=Pin(MISO_PIN, Pin.IN)
)

# ================= 初始化 SD 卡 =================
# 创建 SDCard 对象时传 CS 引脚
sd = SDCard(slot=3, sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN), miso=Pin(MISO_PIN), cs=Pin(TF_CS), freq=20000000)

# ================= 挂载文件系统 =================
uos.mount(sd, '/sd')  # 挂载到 /sd 目录

print("✅ SD 卡挂载成功！")
sectors = sd.ioctl(4, 0)  # ioctl 4 = GET_SECTOR_COUNT
print("SD 卡容量：", sectors * 512 // 1024 // 1024, "MB")
# sd.ioctl(4, 0) 返回扇区数，每个扇区 512 字节
```

**执行逻辑：**
1. `SDCard(slot=3, cs=Pin(TF_CS), freq=20000000)` — 初始化 SD 卡控制器，传入 CS 引脚和频率
2. `uos.mount(sd, '/sd')` — 将 SD 卡文件系统挂载到 `/sd` 路径

> **注意：** MicroPython 的 `SDCard` 类位于 `machine` 模块下：
> ```Python
> from machine import SDCard
> ```

### 3.2 第二步：创建并写入文件

```Python
# 挂载后才能操作，写文件
with open('/sd/test.txt', 'w') as f:
    f.write('Hello from ESP32-S3!')
    f.write('\nDay 17: SD Card File I/O')
    t = time.localtime()
    f.write('\n{:04d}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}'.format(t[0], t[1], t[2], t[3], t[4], t[5]))

print("✅ 文件写入完成")
```

**关键点：**
- 路径以 `/sd/` 开头（挂载点）
- `'w'` 模式会**清空原内容**再写
- `t = time.localtime()` + `format()` 格式化当前时间（MicroPython 无 `strftime`）

### 3.3 第三步：读取文件

```Python
# 读取全部内容
with open('/sd/test.txt', 'r') as f:
    content = f.read()

print("📖 文件内容：")
print(content)
```

按行读取的方式：
```Python
with open('/sd/test.txt', 'r') as f:
    for line in f:
        print("行:", line.strip())  # 去掉换行符
```

### 3.4 第四步：目录操作

```Python
# 1. 列出根目录
print("📂 /sd 目录内容：")
for item in uos.listdir('/sd'):
    print("  -", item)

# 2. 创建新目录
uos.mkdir('/sd/data')
print("✅ 目录 /sd/data 已创建")

# 3. 在新目录中写文件
with open('/sd/data/sensor.log', 'w') as f:
    f.write('temperature: 25.3\n')
    f.write('humidity: 60.1\n')

# 4. 遍历子目录
print("📂 /sd/data 目录内容：")
for item in uos.listdir('/sd/data'):
    print("  -", item)

# 5. 文件信息
stat = uos.stat('/sd/test.txt')
print("📄 test.txt 大小:", stat[6], "字节")
# stat 返回元组，索引 6 = 文件大小（st_size）

# 6. 删除文件
# uos.remove('/sd/test.txt')

# 7. 删除空目录
# uos.rmdir('/sd/data')

# 8. 卸载
# uos.umount('/sd')
```

### 3.5 完整可运行代码

```Python
from machine import Pin, SPI, SDCard
import uos
import time

# ================= 引脚 =================
SCK_PIN = 12
MOSI_PIN = 11
MISO_PIN = 13
TF_CS = 2

# ================= 初始化 SD 卡 =================
print("🚀 初始化 SD 卡...")
sd = SDCard(slot=3, sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN), miso=Pin(MISO_PIN), cs=Pin(TF_CS), freq=20000000)

try:
    uos.mount(sd, '/sd')
    print("✅ 挂载成功！")
    sectors = sd.ioctl(4, 0)  # ioctl 4 = GET_SECTOR_COUNT
    print("  容量: {} MB".format(sectors * 512 // 1024 // 1024))
except OSError as e:
    print("❌ 挂载失败:", e)
    print("  可能原因：SD 卡未格式化 / 接触不良 / 已挂载")
    raise

# ================= 文件写入 =================
print("\n📝 写入文件...")
with open('/sd/test.txt', 'w') as f:
    f.write('Hello from ESP32-S3!\n')
    f.write('Day 17: SD Card File I/O\n')
    t = time.localtime()
    f.write('{:04d}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}\n'.format(t[0], t[1], t[2], t[3], t[4], t[5]))

# ================= 文件读取 =================
print("📖 读取文件:")
with open('/sd/test.txt', 'r') as f:
    print(f.read())

# ================= 目录操作 =================
print("\n📂 /sd 目录内容:")
for item in uos.listdir('/sd'):
    info = uos.stat('/sd/' + item[0]) if isinstance(item, tuple) else uos.stat('/sd/' + item)
    size = info[6]
    print("  {}\t{} 字节".format(item, size))

# ================= 追加写入（日志示例） =================
print("\n📝 追加日志...")
with open('/sd/test.txt', 'a') as f:
    f.write('\n--- 追加日志 ---\n')
    for i in range(3):
        t = time.localtime()
        ts = "{:04d}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}".format(t[0], t[1], t[2], t[3], t[4], t[5])
        f.write('Log entry {} at {}\n'.format(i + 1, ts))
        time.sleep(1)

print("📖 最终文件内容:")
with open('/sd/test.txt', 'r') as f:
    print(f.read())

# ================= 安全卸载 =================
# uos.umount('/sd')
# print("🔌 SD 卡已卸载")
```


---

## 四、LCD + SD 卡协同：SPI 总线切换

**这是本天最核心的避坑点！** LCD 和 SD 卡共用 SPI2 总线，必须正确切换 CS。

### 4.1 错误写法（会冲突！）

```Python
# ❌ 同步操作两个设备 — SPI 数据会互相干扰！
lcd_cs.value(0)   # 选中 LCD
sd_cs.value(0)    # 同时选中 SD 卡
spi.write(...)     # LCD 和 SD 卡都会收到数据
```

### 4.2 正确写法

```Python
def write_lcd(data):
    sd_cs.value(1)  # 先取消选中 SD 卡
    lcd_cs.value(0) # 再选中 LCD
    spi.write(data)
    lcd_cs.value(1) # 取消选中 LCD

def read_sd(buf):
    lcd_cs.value(1) # 先取消选中 LCD
    sd_cs.value(0)  # 再选中 SD 卡
    spi.readinto(buf)
    sd_cs.value(1)  # 取消选中 SD 卡
```

### 4.3 实际使用：从 SD 卡读取显示到 LCD

```Python
from machine import Pin, SPI, SDCard
import uos
import time
import framebuf

# ================= 引脚 =================
SCK_PIN = 12
MOSI_PIN = 11
MISO_PIN = 13
TF_CS = 2
LCD_CS = 39
LCD_DC = 40
LCD_RST = 38
LCD_BL = 41

WHITE = 0xFFFF
BLACK = 0x0000

# ========== 第一阶段：从 SD 卡读取文件 ==========
# ⚠️ 注意：代码上传后请按板子 RESET 按键运行，不要用 Thonny 的"运行"按钮
#    因为软复位不清除外设寄存器，会导致 SPI/LCD 初始化异常
print("📂 读取 SD 卡...")
sd = SDCard(slot=3, sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN),
            miso=Pin(MISO_PIN), cs=Pin(TF_CS), freq=20000000)
uos.mount(sd, '/sd')

with open('/sd/test.txt', 'r') as f:
    text = f.read()
print("读取完成，共", len(text), "字符")

uos.umount('/sd')
sd.deinit()  # 释放 SDCard 占用的 SPI 硬件
print("✅ SD 卡已释放")

# ========== 第二阶段：LCD 初始化 + 显示 ==========
print("🖥️ 初始化 LCD...")

# 重新初始化 SPI（现在 SPI2 已释放）
spi = SPI(2, baudrate=40000000, polarity=0, phase=0,
          sck=Pin(SCK_PIN, Pin.OUT),
          mosi=Pin(MOSI_PIN, Pin.OUT),
          miso=Pin(MISO_PIN, Pin.IN))

# LCD 引脚
lcd_cs = Pin(LCD_CS, Pin.OUT, value=1)
dc = Pin(LCD_DC, Pin.OUT, value=0)
rst = Pin(LCD_RST, Pin.OUT, value=1)
bl = Pin(LCD_BL, Pin.OUT, value=1)

# LCD 辅助函数
def lcd_write_cmd(cmd):
    lcd_cs.value(0); dc.value(0)
    spi.write(bytes([cmd]))
    lcd_cs.value(1)

def lcd_write_data(data):
    lcd_cs.value(0); dc.value(1)
    if isinstance(data, int):
        spi.write(bytes([data]))
    else:
        spi.write(data)
    lcd_cs.value(1)

# LCD 初始化时序
rst.value(0); time.sleep_ms(50)
rst.value(1); time.sleep_ms(150)

lcd_write_cmd(0x11); time.sleep_ms(120)  # SLPOUT
lcd_write_cmd(0x21)   # 颜色反转修正
lcd_write_cmd(0x3A); lcd_write_data(0x05)  # COLMOD 16-bit
lcd_write_cmd(0x36); lcd_write_data(0x08)  # MADCTL BGR模式
lcd_write_cmd(0x29); time.sleep_ms(50)     # DISPON 开启显示 ✅

# framebuf
WIDTH, HEIGHT = 80, 160
buf = bytearray(WIDTH * HEIGHT * 2)
fb = framebuf.FrameBuffer(buf, WIDTH, HEIGHT, framebuf.RGB565)

def display_flip():
    # swap_rb 适配 BGR 模式
    for i in range(0, len(buf), 2):
        buf[i], buf[i+1] = buf[i+1], buf[i]
    lcd_write_cmd(0x2A)  # CASET
    lcd_write_data(b'\x00\x1A\x00\x69')  # x: 26..105 (80px)
    lcd_write_cmd(0x2B)  # RASET
    lcd_write_data(b'\x00\x01\x00\xA0')  # y: 1..160 (160px)
    lcd_write_cmd(0x2C)  # RAMWR
    lcd_cs.value(0); dc.value(1)
    spi.write(buf)
    lcd_cs.value(1)

# 清屏
fb.fill(0x0000)
display_flip()

# 显示文本
lines = text.split('\n')[:16]
y = 5
for line in lines:
    fb.text(line[:10], 0, y, WHITE)
    y += 10

display_flip()
print("✅ 显示完成")
```


---

## 五、进阶拓展：按键事件日志系统

```Python
from machine import Pin, SPI, SDCard, Timer
import uos
import time

# ================= 配置 =================
SCK_PIN = 12
MOSI_PIN = 11
MISO_PIN = 13
TF_CS = 2
KEY_PIN = 0  # BOOT 按键

# ================= 硬件初始化 =================
spi = SPI(2, baudrate=20000000, polarity=0, phase=0,
          sck=Pin(SCK_PIN, Pin.OUT),
          mosi=Pin(MOSI_PIN, Pin.OUT),
          miso=Pin(MISO_PIN, Pin.IN))

sd = SDCard(slot=3, sck=Pin(SCK_PIN), mosi=Pin(MOSI_PIN), miso=Pin(MISO_PIN), cs=Pin(TF_CS), freq=20000000)
uos.mount(sd, '/sd')

key = Pin(KEY_PIN, Pin.IN, Pin.PULL_UP)

log_file = '/sd/key_log.txt'

# ================= 写日志函数 =================
def write_log(msg):
    t = time.localtime()
    ts = "{:04d}-{:02d}-{:02d} {:02d}:{:02d}:{:02d}".format(t[0], t[1], t[2], t[3], t[4], t[5])
    with open(log_file, 'a') as f:
        f.write('[{}] {}\n'.format(ts, msg))
    print("📝 日志:", msg)

# ================= 按键状态机 =================
last_key_state = 1
debounce_timer = 0

def key_scan(t):
    global last_key_state, debounce_timer
    current = key.value()
    if current != last_key_state:
        debounce_timer += 1
        if debounce_timer >= 10:  # 10ms 消抖
            debounce_timer = 0
            if current == 1:
                write_log("KEY released")
            else:
                write_log("KEY pressed")
            last_key_state = current
    else:
        debounce_timer = 0

# ================= 启动定时器扫描 =================
Timer(0).init(period=1, mode=Timer.PERIODIC, callback=key_scan)

print("✅ 日志系统已启动，按下 BOOT 按键测试")
print("   日志文件:", log_file)

# 主循环
count = 0
while True:
    time.sleep(5)
    count += 1
    # 每 5 秒写一条心跳日志
    write_log("Heartbeat #{} (alive)".format(count))
```


---

## 六、常见问题与避坑

| 问题 | 原因 | 解决 |
|------|------|------|
| 挂载失败 `OSError` | SD 卡未格式化 / 接触不良 | 在电脑上格式化为 FAT32；重新插拔 |
| SD 卡初始化成功但读写卡死 | SPI 频率过高，线损大 | 降低 `baudrate` 到 10MHz 或 5MHz |
| 操作 LCD 正常，但不显示 | 忘了切换 CS | 访问 LCD 前 `sd_cs.value(1)` |
| 文件写入后读出来是乱码 | 模式用了 `'wb'` 二进制写 / 编码问题 | 用 `'w'` 文本模式 |
| SD 卡容量显示为 0 | 未正确挂载 | 先 `uos.mount()` 再访问 |
| `open()` 报错 `OSError: 17` | 文件已存在且用 `'x'` 排他模式 | 用 `'w'` 覆盖或 `'a'` 追加 |

---

## 七、本天重点总结

| 知识点 | 掌握程度 |
|--------|---------|
| ⭐ SPI 总线复用 + CS 片选切换 | **必须理解** — LCD 和 SD 卡共用 SPI2 |
| ⭐ SD 卡挂载流程 `SDCard → mount → 文件操作` | **必须掌握** |
| ⭐ 文件读写 `open()` + 模式选择 | **必须掌握** |
| ⭐ 目录操作 `uos.listdir/mkdir/remove` | **必须掌握** |
| ⭐ LCD 显示 SD 卡文件内容 | **综合练习** |
| 🔥 日志系统：RTC 时间戳 + 按键事件自动写 SD 卡 | **进阶拓展** |

---

## 课后练习

1. **基础**：挂载 SD 卡，创建一个 `info.txt`，写入板子信息（芯片型号、Flash 大小、当前时间）
2. **提高**：读取 SD 卡中的文本文件，内容显示在 LCD 上（超出屏幕可翻页，多个文件可切换）
3. **进阶综合**：按键日志系统 — 每按一次 BOOT 键，在 SD 卡写入一条带时间戳的日志；LCD 显示最近 5 条日志
