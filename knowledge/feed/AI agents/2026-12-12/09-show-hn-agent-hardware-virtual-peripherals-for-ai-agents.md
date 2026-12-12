---
title: "Show HN: Agent-hardware – Virtual peripherals for AI agents"
source: "Hacker News Top + Show HN"
url: "https://github.com/gkurt/agent-hardware"
date: "2026-12-12"
topic: "AI agents"
type: "article"
read: false
summary: "I built agent-hardware because some applications rely on hardware peripherals to test certain features. Agents often skip testing those parts, or test them with mocked code. Those untested cases are usually the edge cases that the agents are rarely trained on. Many bugs appear in those areas when such code is released to real users. By using agent-hardwar... (Local summary fallback used.)"
---

I built agent-hardware because some applications rely on hardware peripherals to test certain features. Agents often skip testing those parts, or test them with mocked code. Those untested cases are usually the edge cases that the agents are rarely trained on. Many bugs appear in those areas when such code is released to real users. By using agent-hardware, my agent found multiple bugs in a real desktop app I am developing. The bugs only appeared when 3 displays were connected. I had only 2 physical displays, and I was able to emulate one extra display using agent-hardware. I also found bugs thanks to the virtual keyboard and touchscreen devices. It works in Windows, Linux, macOS, VMs, CI (GitHub Actions), and cloud sandboxes. Some devices won't work in sandboxes because of omitted kernels. And USB devices don't work in macOS (unless you build locally) until I get HID entitlement from Apple (working on that). The full list of devices that can be emulated currently: - Keyboard, mouse - Gamepad, touchscreen, pen - Webcam - Microphone, speaker - Headset - USB stick - Serial port, GPS receiver - Security key, sensors, battery - Smart card reader - Printer, scanner - MIDI - Monitor It's difficult but I am planning to add support for Bluetooth and network adapters in the future. Let me know what you think, and how you would use it.
