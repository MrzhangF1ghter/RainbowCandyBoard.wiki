**step1:** 请先安装git工具，若无安装，请参照彩虹板源代码获取教程第一步<br>
**step2:** 通过git获得wiringPi的源代码<br>
**step3:** `git clone git://git.drogon.net/wiringPi`<br>
**step3:** 进入wiringPi目录并安装wiringPi<br>
`cd wiringPi`<br>
./build<br>
build脚本会帮助你编译和安装wiringPi<br>
**step4:** 测试是否安装成功<br>
终端输入`gpio -v`将会显示wiringPi库版本信息<br>
输入`gpio readall`将显示引脚状态
<img src="https://img.alicdn.com/imgextra/i2/1887229091/O1CN012H1j61PT22a9kR9_!!1887229091.png" width = "80%" height = "80%" alt="gpio" /><br>
**step5:** 若要更新wiringPi库，则与获取彩虹板源代码中的更新相同<br>
`cd wiringPi`<br>
git pull origin<br>