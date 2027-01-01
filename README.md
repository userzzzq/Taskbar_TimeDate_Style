# Taskbar_TimeDate_Style
Windows任务栏显示：时分秒+日期+星期（大字号）

EXE单文件便携版，体积不到1MB，占用内存2MB。

做这个软件的起因是觉得Windhawk太臃肿。（体积1GB多，零散文件1万多个）

实现：调整Windows11任务栏时间区域的样式，上下两行，上行是时间（时:分:秒），下行是日期（m-d）和星期，字体用Arial，16px，整体左右居中+上下居中。

软件没有主界面，打开软件后会常驻系统托盘，右键菜单有三项：1、浅色文字（#EEEEEE），2、黑色文字，3、退出。退出软件（或强制结束进程）后会恢复Win11默认的时间日期样式。

提供两个版本：英文星期（3字母缩写）、中文星期（周一、周二……）。

如果需要开机自启动，将exe文件复制到以下路径即可：

"%AppData%\Microsoft\Windows\Start Menu\Programs\Startup"

▼截图预览：

<img width="451" height="159" alt="PixPin_2027-01-01_13-27-10" src="https://github.com/user-attachments/assets/b3758c87-6262-49e5-96cc-ceee1a9f12b6" />


