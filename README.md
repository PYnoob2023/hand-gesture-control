# Hand Gesture Control · 计算机视觉手势控制

基于 OpenCV 与 MediaPipe Hands 的桌面手势控制工具：通过普通摄像头实时识别手部 21 个关键点与手指关节夹角，将常见手势映射为窗口控制、滚轮滚动、空格播放/暂停与系统音量调节。

A desktop hand-gesture controller built with OpenCV and MediaPipe Hands. It tracks 21 hand landmarks in real time via a standard webcam and maps finger-angle gestures to window actions, mouse scrolling, spacebar media control, and Windows system volume.

---

## 功能与手势对照 / Gestures & Actions

| 手势标识 / Gesture | 手势说明 / Description | 触发操作 / Action |
|---|---|---|
| `five` | 五指张开 (Open palm) | 最大化当前活动窗口 / Maximize active window |
| `fist` | 握拳 (Closed fist) | 切换系统静音 / Toggle system mute (Windows) |
| `one` | 伸出食指 (Index finger) | 鼠标滚轮向上 / Scroll up |
| `two` | 食指 + 中指 (Two fingers) | 鼠标滚轮向下 / Scroll down |
| `three` | 三指手势 (Three fingers) | 增加系统音量 / Volume up (Windows) |
| `gun` | 拇指 + 食指 (Thumb + index) | 减小系统音量 / Volume down (Windows) |
| `thumbUp` | 大拇指朝上 (Thumbs up) | 模拟按下空格键（播放/暂停）/ Press `Space` |
| `six` | 拇指 + 小指 (Shaka / Six) | 退出识别并返回 GUI / Exit detector and return to GUI |

> 按 `Esc` 键可随时关闭摄像头识别窗口。

---

## 运行环境 / Requirements

- **OS**: Windows 10 / 11（音量控制依赖 Windows Core Audio 的 `pycaw` 与 `comtypes`）
- **Python**: 3.8 – 3.11（需与当前 `mediapipe` 版本兼容）
- **Hardware**: 可用摄像头 / Webcam

---

## 快速开始 / Quick Start

```bash
git clone https://github.com/PYnoob2023/hand-gesture-control.git
cd hand-gesture-control
pip install -r requirements.txt
```

通过图形界面启动 / Launch via Tkinter GUI:

```bash
python GUI.py
```

或直接启动手势识别 / Or run the gesture detector directly:

```bash
python gesture_controller.py
```

---

## 项目结构 / Project Structure

```text
hand-gesture-control/
├── GUI.py                 # Tkinter 启动器与手势说明界面
├── gesture_controller.py  # MediaPipe 手势识别与系统控制主程序
├── requirements.txt       # Python 依赖列表
└── LICENSE                # MIT License
```

## 注意事项 / Notes

- `GUI.py` 中附带了一个本地快捷按钮示例（默认指向 `C:\Program Files\bilibili\哔哩哔哩.exe`），如本机未安装或路径不同，可在 `GUI.py` 中自行修改。
- 识别效果受环境光线、背景对比度与手部遮挡影响，建议在光线充足环境下将整只手置于画面中。

## License

MIT License — see [LICENSE](LICENSE).
