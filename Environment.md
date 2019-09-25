# Environment
|  Item  |  Value  |
| ------ | ---- |
|  H/W   |  Raspberry Pi 3 Model B Plus Rev 1.3 |
|  OS    |  Raspbian GNU/Linux 9 (stretch)  |
| Lepton 3.5 |  FLIR:500-0771-01  |
| Lepton Breakout Board |  FLIR:250-0587-00  |

## H/W

~~~
pi@raspberrypi:~ $ echo `cat /proc/device-tree/model`
-bash: warning: command substitution: ignored null byte in input
Raspberry Pi 3 Model B Plus Rev 1.3
~~~

## OS

~~~
pi@raspberrypi:~ $ cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 9 (stretch)"
NAME="Raspbian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
VERSION_CODENAME=stretch
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"

~~~
