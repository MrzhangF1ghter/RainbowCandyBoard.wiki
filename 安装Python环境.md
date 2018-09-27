**step1:** 首先我们要安装python-dev工具，在终端中输入:<br>
`sudo apt-get install python-dev`<br>
如果在过程中出现错误，尝试更新软件源,然后再重试：<br>
`sudo apt-get update`<br>
**step2:** 安装RPi.GPIO和spidev<br>
先下载安装包（RPi.GPIO安装包和spidev安装包，参见：
https://pypi.python.org/pypi/RPi.GPIO  
https://pypi.python.org/pypi/spidev ），然后通过ftp等方式把下载好的文件解压到树莓派上。   
**step3:** 接着进入对应的文件夹内，进行安装<br>
`cd RPI.GPIO.XXX/`<br>
`sudo python setup.py install`<br><br>
`cd spidev-x.x/`<br>
`sudo python setup.py install`<br><br>
**step4:** 安装smbus库，I2C接口库函数<br>
`sudo apt-get install python-smbus`<br>
**step5:** 安装serial库，UART接口库函数<br>
`sudo apt-get install python-serial`<br>
到此，Python开发环境安装完成<br>