# Taskbar_TimeDate_Style
Windows任务栏显示：时分秒+日期+星期（大字号）

EXE单文件便携版，体积不到1MB，占用内存2MB。

做这个软件的起因是觉得Windhawk太臃肿。（体积1GB多，零散文件1万多个）

实现：调整Windows11任务栏时间区域的样式，上下两行，上行是时间（时:分:秒），下行是日期（m-d）和星期，字体用Arial，16px，整体左右居中+上下居中。

软件没有主界面，打开软件后会常驻系统托盘，退出软件（或强制结束进程）后会恢复Win11默认的时间日期样式。

托盘右键菜单有5条如下。菜单用深色模式。用蓝色小圆点表示当前处于哪一项菜单状态。
- 浅色文字 Light text on taskbar
- 黑色文字 Dark text on taskbar
- 中文星期 Weekday in Chinese
- 英文星期 Weekday in English
- 退出 Exit

如果需要开机自启动，将exe文件复制到以下路径即可：

"%AppData%\Microsoft\Windows\Start Menu\Programs\Startup"

▼中文星期：

<img width="447" height="165" alt="PixPin_2027-01-01_20-57-17" src="https://github.com/user-attachments/assets/b62f9cd1-128e-4cb9-b5bf-f97d7930e5ac" />


▼英文星期：

<img width="440" height="160" alt="英文截图" src="https://github.com/user-attachments/assets/8c7f2046-3f30-40f3-b336-44d39a646e7b" />


▼托盘菜单：

<img width="488" height="338" alt="PixPin_2027-01-01_20-56-48" src="https://github.com/user-attachments/assets/8d1679e1-2e9b-4920-9666-578fca829fdc" />







