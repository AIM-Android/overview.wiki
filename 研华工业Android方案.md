# 1.工业Android现状
Android系统已经是当今世界使用最为广泛的操作系统，在手机平板等一些消费类电子产品中，以占有统治地位，由于其强大的生态，友好的UI界面，便利的操控性，对5G,WIFI等模块的广泛支持，以及开源免费，近年来，工业产业对Android系统的需求也日益增多，Android系统已越来越广泛的应用在工业相关的产品上，其重要性日渐凸显。特别是在零售，工业HMI，智慧医疗，物流等产业，工业Android需求已经呈爆发式增长。

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158570412-7f298d44-b43a-4ac3-bfaf-563fe67db4cd.png">

但在实际使用中，因为工业产业应用场景和手机等终端设备的使用场景大不一样，我们的客户在工业中使用Android都遇到了一些原生Android无法满足的功能，需要要对Android系统进行改造，客制，才能较好的使用到工业现场。但是，对于上层开发人员，一般都是比较熟悉上层应用开发和行业的业务逻辑，而对Android底层和框架层的开发知之甚少，很难去按照工业需要改造系统，这也成为Android系统在工业应用必需要解决的痛点。可以说，打造一个适合工业应用场景的Android系统，对于当前工业Android应用是有非常大的迫切需求的。
我们先回过头来看看工业应用场景下，相对于手机等终端消费类电子Android产品，有哪些不一样：
* 现场无人值守
* 设备部署分散
* 企业级安全保障
* Kiosk支持
* 工业周边支持
* 工业通信协议支持
* 稳定性和可靠性
* X86，ARM多种平台支持

基于以上一些工业场景，就延伸了相应的工业需求，比如远程设备管理，Kiosk模式，工业协议支持，安全解决方案等等，基于这些市场需求，很多工控厂商或行业软件集成商，如：Zebra，Elo, Honeywell等，都已经提供或正在持续完善工业Android系统解决方案，希望能够成为工业Android解决方案领导厂商，以获得更大的市场份额，并且也出现了一些能够提供工业Android解决方案的纯软件公司，如Airwatch, SOTI,APPtec360等，相信也是看到了这个市场重要性和成长性。
对于研华而言，我们在2020年，甚至更早一些时候，就已经认识到Android系统在工业应用中的的重要性，因为研华有很多适用于零售，车载，工业HMI等场景下的嵌入式产品，近年来，研华也有大力推出ARM产品，这些行业场景中，很多客户已经导入Android系统，对Android需求已成爆发态势，我们收到的需求，在这两年明显快速增长，所以在工业Android解决方案上，研华一定要能够提供高度稳定可靠的一站式工业Android解决方案，其中提供包括工业周边模块SDK开发包，Android设备管理方案，Android APP分发部署，Android设备云边协同等跟工业需求密切关联的整体解决方案和开发套件，并且根据发展趋势和市场反馈，不断精进和完善，以持续增加Android产品市场竞争力。
研华希望通过提供工业Android方案和开发服务，构建工业Android之核心能力,打造完整Android端到云解决方案，并结合研华硬件产品，整合成一个经过充分验证的完成解决方案，帮助客户快速构建他们的领先的工业Android系统解决方案。

# 2.研华工业Android总体介绍
## 2.1什么是研华工业Android方案
一站式工业Android解决方案，根据工业场景的应用需求，研华针对标准Android系统进行了专业优化，包括稳定性，可靠性的提升，启动速度的优化，工业外设的支持，企业级安全设定等系统级优化。同时提供Kiosk模式管理，远程桌面，远程应用程序OTA，远程设备管理，私有应用商店，数据快速上云等多种工业需求方案。让客户可以快速根据需求，专注业务逻辑，快速完成系统方案开发整合，实现快速产品发布和落地。
## 2.2优势
* 完善的工业周边模块和外设支持
* 企业级Android系统安全设定
* 提供工业应用开发SDK和参考示例程序
* 各种工业应用加值软件（Kiosk管理，远程桌面，异常检测......）
* 提供远程设备管理解决方案
* 提供私有Android应用商店
* 开放的数据上云和云边协同方案
## 2.3 系统架构

<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158542022-32c44a29-686b-4e57-8418-46ed40e4d282.png">

##2.4支持硬件产品
后续介绍的Android软件方案理论上可以支持所有研华Android产品，目前有在多种研华Android产品上进行了测试验证，包括X86, NXP iMX6/iMX8, Rockchip  Rk3288/3399 ，QUALCOMM等一些平台的支持。
验证的研华产品有：
* AIM系列工业平板（Android 6, Android 10）
* PPC/TPC工业HMI产品(Android 6, Android 8, Android 10)
* ITA轨道交通产品 (Android 10)
* UPOS智慧零售(Android 6, Android 8, Android 10)
* 智慧医疗产品(Android 6, Android 8, Android 10)
* 车载产品(Android 6, Android 8, Android 10)
研华同时也支持软件和配套硬件的客制。
## 2.5需求场景
研华工业Android方案可以满足下列的使用场景和需求：
* 需要连接各种工业外设的场景
* 需要做Kiosk解决方案的场景
* 对Android设备需要做企业级安全设定的场景
* 需要做远程应用管理和更新的场景
* 需要远程推送文件的场景
* 需要做远程设备监控管理的场景
* 需要基于Android系统进行数据上云的场景

<img width="452" alt="image" src="https://user-images.githubusercontent.com/20899121/158544823-a77f9efd-24ff-41d4-9484-33627c95d46a.png">

# 3.研华工业Android设备端加值方案
## 3.1工业外设支持及开发包
(1)Android支持工业外设
研华Android系统支持各种常见的工业模块，对于需要二次开发的模块，提供二次开发SDK和示例程序。详细请在研华官网或联系研华销售进一步了解。
* [扫码枪](https://www.advantech.com.cn/products/barcode-scanner/sub_a102408c-aee6-4fbb-9c09-53e7bc9f0bc2)
* [iDoor模组（WIFI,蓝牙,GPS,CAN, 串口,GPIO...）](https://www.advantech.com.cn/products/advantech-idoor-module/sub_efdb96af-a8f7-4cde-9592-dbf5c9794d16)
* [打印机](https://www.advantech.com.cn/products/thermal-printer/sub_d5b17c00-57dc-4201-856d-f9115a6efc2a)
* [4G/5G](https://www.advantech.com.cn/products/aiw-300-series-(lte-4g-5g)/sub_0201e448-2599-465f-bb70-88d04b84917c)
* [WIFI/BT](https://www.advantech.com.cn/products/aiw-100-series-(wi-fi-4-5-6-6e)/sub_1-2r51yz)
* [RFID](https://www.advantech.com.cn/search/?q=RFID&st=product&sst=Products)
* [Vehicle Docking Station(CAN, 串口，GPIO,GPS...)](https://www.advantech.com.cn/search/?q=Vehicle%2BDocking&st=product&sst=Products)

Android可以支持的外设种类和模块不限于上面所列，如果你采用研华产品，我们也提供客制化支持服务。

(2)研华MRM (Mobile Resource Management) SDK开发包
MRM开发包提供了各种API，包括电源管理，DIO，CAN，显示等等，请参考下列网址，获取MRM相关详细说明和参考代码：<br>
MRM开发文档：https://github.com/AIM-Android/MrmSdk/wiki<br>
MRM开发参考代码：https://github.com/AIM-Android/MrmSdk<br>
MRM开发包需要配套的硬件支持，如果有相关需求，可以联系当地销售，了解详细情况。

(3)研华扫码枪SDK开发包
* 支持Newland EM 2096 and Honeywell n3680
* 支持基于SDK开发（广播消息）
* 支持键盘输入模式
* 提供ScannerWedge应用对扫码枪进行配置
* 提供基于SDK的开发包和参考源码：
详细说明和参考代码：https://github.com/AIM-Android/ScannerWedgeSample

(4)串口SDK
Android上串口的SDK是标准的，可以参考 GitHub上的一些例子来开发串口应用程序。
下面是github上面的android串口开发参考代码

https://github.com/kongqw/AndroidSerialPort<br>
https://github.com/cepr/android-serialport-api

# 3.2企业级安全配置管理
你是否非常在意企业设备的数据安全？是否希望限制设备的某些能力？是否希望所有设备都拥有同样的设定？是否希望设备使用者总是在企业限制的能力范围使用设备？对于工业Android设备来说，我想安全肯定是重中之重，是大家首要考虑的，比如，你可能需要彻底禁止ADB调试功能，你可能需要在平时正常使用时禁止USB的功能，只有在需要时在开放，或者，你不允许设备使用者随意安装APP应用到工业设备，或者随意卸载已有的应用，你也不想让设备的使用者将设备连接到不安全的WIFI，而只能连接固定设置好的WIFI，或者对系统密码设定的复杂度有一定强制要求，不能设置简单密码等等，我想，应该很多工业Android客户都有这样的需求，希望实现这些安全相关设定，并且只有管理员才能设定，设定好了以后，一般的设备的使用者是无法去改变这些设定的，即使他能完全操作设备，能够打开系统设定页面，也无法改变这些安全设定。
如果以上的安全场景，就是你的需求，那么研华SecurePolicySetting企业安全配置管理方案，其丰富的设定功能就会满足你的对Android系统安全的各种设定需求。
其实，Google官方也有意识到了这个企业需求，面向企业Android应用场景，推出了企业安全相关的AER认证和企业移动管理EMM方案，研华SecurePolicySetting方案，正式基于google安全方式的一个实现，无需任何花费巨大的人力，物理，财力去通过Google的GMS，AER相关认证，另外，在中国大陆等一些无法使用Google服务的地域，将无法使用Google相关方案，研华SecurePolicySetting，它不仅可以对Android设备进行通用设定、系统设定，最关键的是它可以进行设备企业管理级别的安全设定，这些安全设定是标准的settings app所无法完成的。SecurePolicySetting应用可以通过特殊方式获得Device Owner权限从而成为DPC应用，之后它可以对Android设备进行高级别的设定，从而限制设备使用者对设备操纵的范围，提升设备安全，例如：SecurePolicySetting可以禁止设备的蓝牙、GPS、相机能力；可以限制USB传输的能力；可以将设备锁定到目标WIFI；可以对锁屏密码、屏幕休眠时长、时间与时区、锁屏通知进行限制......等等这些能力可以结合具体的应用场景组合延展出个性化的企业设备管理方案。
一台Android设备上，研华SecurePolicySetting添加的设定是无法由设备持有者或者其它软件进行更改的，只有管理员可以在后台借助其它软件进行更改，这一特性保证了SecurePolicySetting设定项的安全性，不会被设备持有者更改，不会受到其它应用的篡改，也不会因reboot而失效，让设备完全由企业管理员进行管理，这也是“安全性”的体现之处。
此外，SecurePolicySetting还可以结合研华AppHub远程设备管理软件，打造出Google 提出的EMM企业级管理软件，非常适合于对企业设备安全要求较高的场景。

### 3.2.1设定内容
研华企业安全设定可以设定很多安全选项，并还在持续增加和完善中，目前已支持如下安全设定项：
1)蓝牙
开闭蓝牙、禁用蓝牙功能。
禁用蓝牙功能可以禁止以任何方式开启设备蓝牙，蓝牙传输不再是设备数据安全隐患。
2)WiFi
开闭WiFi、禁用WiFi、锁定到指定WiFi等。
锁定WiFi可以保证设备总是连接到目标WiFi无法切换。
3)USB
禁用USB传输。
可以禁止通过USB的方式获取设备内部数据，保护设备数据安全。
4)定位
开启定位、禁用定位。
5)ADB
开启ADB、禁用ADB。
开启ADB可以使设备进入开发者模式，方便开发人员操作；禁用ADB可以防止以任何方式开启ADB从而深度控制设备。
6)锁屏页
锁屏密码最低复杂度要求、锁屏密码最低长度要求、禁止可信代理解锁、禁止显示通知、设置解锁方式。
目的在于提高锁屏密码质量，禁用其它取巧解锁方式，通过提高解锁门槛保护设备安全。
7)屏幕超时
设置超时时长、设置可选的超时时长范围、禁止修改超时时长。
可以将设备锁屏超时固定在某个值或某个范围内。
8)音量和背光
调节音量、禁止调节音量、禁用麦克风并静音、调节背光、自动背光。
9)时区
自动时区和时间、禁止修改时区和时间。
10)其它
禁用相机、禁用截图功能、禁用自动密码填充、记录设备安全日志、屏幕自动旋转。
禁用相机、截图、密码填充都可以保护设备数据安全，安全日志可以记录设备行为，便于了解设备运行情况，并进行异常情况分析。
更多安全设定功能，正在持续增加中。

### 3.2.2一站式配置管理工具
研华SecurePolicySetting是一个无UI界面的后台服务程序，它需要搭配其它的配置工具软件完成设备的设定工作。目前，我们已经提供了两种方案来与SecurePolicySetting交互完成相关设定动作，如下图：

<img width="446" alt="image" src="https://user-images.githubusercontent.com/20899121/158547301-3dba85ec-5f6c-418f-a01c-c17a910807aa.png">

图：设备安全管理方案
从上图，可以看到，有两种方式，可以来对Android设备进行企业级安全设定，客户可以根据需求选择适合的方案：
一种是结合AppHub远程设备管理方案，从远端对Android设备进行安全设定
一种是通过手机APP，通过扫码方式，直接对手边的设备进行安全设定
1)基于AppHub的远程设定方案
AppHub是一套远程设备管理系统，有很多功能，安全设定只是它其中一个功能，详细了解可以查看第四章内容，AppHub需要部署一个AppHub的服务器，服务器可以集中管理很多Android设备，管理员通过浏览器访问AppHub服务器，就可以实现对Android设备的管理，对于安全设定功能，也是一样，管理人员通过网页方式，在网页上进行安全设定，然后将安全设定远程推送到Android设备上，当然这里有个前提，就是Android设备需要安装Agent客户端软件，和AppHub服务器建立网络连接，从而实现远程配置设备的目的。
AppHub也支持将配置导出为.yaml文件，用户可共享文件实现一套配置在多台设备间复刻的效果，非常适合同一企业内或同一类型设备的配置需求。通过AppHub,也可以实现对Android设备的批量设置。
下面是针对Android平台已经实现的功能，用户可以通过访问AppHub网页，在网页上对设备进行设定，相关功能设定界面如下：
* 网络相关设定

<img width="444" alt="image" src="https://user-images.githubusercontent.com/20899121/158547436-8699296f-50ff-4ae6-91ae-020f1e0c71be.png">

* 系统相关设定

<img width="442" alt="image" src="https://user-images.githubusercontent.com/20899121/158547556-4ca41d9e-9977-4549-9e23-1384f8c62dfa.png">

* 安全相关设定

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158547642-db49d4ff-3ebd-427f-aeec-f1c814a7e910.png">

通过网页端的设定，就可以将这些配置推送到设备，在设备端起效，设备端的用户则无法改变这些设定和安全策略。

2)基于手机APP的现场设定方案
手机App能够设定的选项和Web设定是一样的，只是不需要搭建一个集中的服务器，只需要借助一个Android手机，安装一个App, 就可以安装的对工业Android设备进行安全设定和配置，非常方案，但无法做远程配置设备，一定要手机和设备在同一个网络内。相关配置界面如下：
* 网络配置：

<img width="229" alt="image" src="https://user-images.githubusercontent.com/20899121/158547763-f15586d7-7e00-4329-8dce-2acf501e7bb2.png">

* 系统配置：

<img width="221" alt="image" src="https://user-images.githubusercontent.com/20899121/158547813-fc713f1c-3144-4002-aeb5-ea0b6ce5fe31.png">

* 安全设定：

<img width="231" alt="image" src="https://user-images.githubusercontent.com/20899121/158547874-2cf13d0c-e448-4340-b2c3-3a672ac2e46c.png">

图：DeviceStaging配置设备界面
手机端的配置设定后，可以通过扫码的方式，快速将这些配置传递到Android设备端，在设备端生效。同样，设备端的用户是无法改变这些设定的。同时，手机端应用还可以保存这些配置，在需要的时候，可以调出配置文件，直接配置到需要需求设备。

### 3.2.3开放二次开发接口
如果客户觉得上述两种配置工具都不是能够很好满足，或者希望将配置功能集成到自己的解决方案中，那也可以选择开发私有的配置工具软件。SecurePolicySetting提供了SDK开发包，使用此SDK，客户可以开发满足自身需求的配置工具，同样可以操控SecurePolicySetting实现设备安全配置目的。

###3.2.4应用场景
SecurePolicySetting重在设备设定，按照目前的软件架构方式，它支持单一项和批量项的设定场景。但是结合用户场景，我们更推荐文件式（批量项）的设备配置方式或定制化的EMM（企业移动管理）企业级管理方案。
所谓文件式配置，是指客户可以首先分析自身需求，罗列具体的配置要求；其次使用DeviceStaging/AppHub组合搭配不同的配置项，并创建相应的配置文件；最后将规划的配置文件处理后无差别地下发至目标设备群，达到对辖区内设备的统一设定管理。
在EMM方案中，我们可以为客户定制系统，并预装SecurePolicySetting、预置配置文件，在设备首次开机后强制执行相关设定，这样所有的设备在使用阶段都可以保证有一样的配置，避免设备使用者对设备进行企业不允许的操作，这对企业管理设备而言安全性更高。目前，SecurePolicySetting已支持30余项设定，另有更多设定正在解锁中，未来对企业设备管理感兴趣的客户可以借助SecurePolicySetting EMM方案实现更多的功能。

## 3.3Kiosk设定管理
Kiosk管理工具可以将任意一个应用设置成开机全屏自动全屏启动，Android系统的状态栏和导航栏也会自动隐藏，如果设备工作在这种模式，我们就称为Kiosk模式。
在日常生活中，也我们也可以看到很多设备工作在Kiosk模式，比如：自助机，数位广告机，导览设备，ATM机，POS收银机等等。还有一些我们平时见不到的场景，如果工厂产线，工业自动化现场的设备，一版也会工作在Kiosk模式，即开机就运行业务程序，而不是启动到系统的桌面。
kiosk管理软件的功能：就是可以将客人第三方App，设置成为kiosk APP，开机后会自动启动该app，一般Kiosk应用场景对安全性要求也较高，所以，想要退出Kiosk模式，需要管理员输入正确密码才能退出。
研华kiosk管理方案的功能及优势：
* 可以将任意APP应用设置成Kiosk开机自动全屏启动应用，自动隐藏状态栏和导航栏
* 提供基于Web浏览器的Kiosk应用，可制成Web应用URL访问白名单
* 对管理工具，可根据需求设定密码；
* 可以禁止卸载，安装App应用；
* 可设置管理App应用白名单；
* 可修改系统参数；
管理工具主要界面如下:

<img width="439" alt="image" src="https://user-images.githubusercontent.com/20899121/158548501-f0e24739-d7f5-43a1-9d64-c590ce12171b.png">

在上图中，选择你需要设置成Kiosk模式的App进行设定即可，选择的App就可以开机自动全屏启动。
如果是想开机直接打开浏览器，并访问某个网页，我们在Kiosk管理工具中内置了webview组件（Firefox, chrome等浏览器，无法自动隐藏浏览器自身的菜单，工具栏，导航栏等，所以无法做到真正的Kiosk）。通过我们内置的webview组件，可以做到真正的web Kiosk，相关操作如下：
webview URL，点击下图中的WebStation Setup.

<img width="448" alt="image" src="https://user-images.githubusercontent.com/20899121/158548549-989aba05-907b-4d1c-9b22-76d5bab933d8.png">

输入你希望Webview默认访问的网页

<img width="468" alt="image" src="https://user-images.githubusercontent.com/20899121/158548604-48c78b7c-e5a1-442c-8869-7dcc9a7744e4.png">

选中WebStation图标，将它设置为Kiosk应用，WebStation就会全屏显示，并展示刚才设定的网页。即使重启后，WebStation仍会自动全屏启动，并展示该网页。
<img width="449" alt="image" src="https://user-images.githubusercontent.com/20899121/158548641-3f4f8eb3-1d77-4305-aecb-0deb6cec7441.png">

这就是展示的效果，可以开到，已经看不到Android的桌面了，也看不到Android设备的状态栏和导航栏。

<img width="449" alt="image" src="https://user-images.githubusercontent.com/20899121/158548682-2a8cbfe1-7e3c-4526-949d-9ed7fb36eab4.png">

也可以设定其他应用作为Kiosk应用，比如设置第三方Firefox 作为kiosk APP，选中Firefox，点击Lock & Launch，就可以完成设定：

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158551397-3290f424-913c-49bf-9011-bc47a363bb69.png">

<img width="447" alt="image" src="https://user-images.githubusercontent.com/20899121/158551398-be191c81-3b38-4445-aeec-22346869f5c7.png">

一旦设定好以后，每次开机都会自动全屏启动，那万一要回退到到桌面，做一些操作，或者要修改设置另一个APP为Kiosk App，要如何退出呢？
退出kiosk mode相关操作:
屏幕左上角，从左往右拉，并持续一秒以上的手势，会触发退出kiosk mode的处理程序，弹出输入密码的对话框。

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158551445-bd6c8ab8-da79-44be-83c1-6d518ef69738.png">

输入正确密码后，就可以退出。密码可以有管理员设置和修改。
<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158551525-4c3d6a85-0626-496c-bc20-9a1f312ac94e.png">

如果需要远程设定和控制设备的Kiosk模式，我们提供的AppHub远程设备管理方案可以满足你的需求，详细参见第4章。

## 3.4远程桌面
你有没有遇到过需要远程操作Android设备的需求呢？其实一般Android手机的用户，应该是没有这样的需求，因为手机是个人的私密设备，应该是不希望有人可以远程连接到你的手机上来，但如有是工业Android设备，其实远程桌面这种需求还是比较常见的，有了远程桌面功能，就可以远程操作设备，出现问题时，也可以远程来解决问题，当Android系统本身，并没有这样的功能，而且，作为工业Android系统，远程桌面的安全性，也是必须要考虑的，如果你有这样的需求，那刚好，研华工业Android系统内置了Android Agent，Android Agent集成了这种远程桌面功能。
你在Android Agent App主界面可以看到的Remote  Assistance选项，这正是我们的远程桌面功能，如下图：

<img width="447" alt="image" src="https://user-images.githubusercontent.com/20899121/158551669-189ff197-2097-4d8a-97e2-06b8fc8437ed.png">

进入该功能页面后你可以看到一个Switch开关让你去开启远程桌面功能。
<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158551711-0858a69e-0079-43f2-8e58-7dbdab0f6a21.png">

当你打开Switch后会看到一个Address和Password的信息。Address是远程客户端连接你的设备时需要访问的地址，Password是一个随机密码，当你通过客户端访问这个设备时需要你提供该密码，这样也保证了设备的安全性。

<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158551783-c8e0a7b5-0b7a-4b76-a5d7-b1d148647dbd.png">

通过上面在设备端打开远程协助功能后，你就可以通过在任意的远程设备上，通过VNC 客户端来访问该设备了（我们的远程桌面功能是基于标准VNC协议的），当然，VNC 客户端程序需要和设备在同一个网络内。VNC 客户端程序有很多种，我们推荐使用的VNC Viewer。如下先在VNC Viewer的页面输入设备端提供的地址。
<img width="438" alt="image" src="https://user-images.githubusercontent.com/20899121/158551819-23f654d8-2107-4cd4-a4c7-8e7934eb3cdc.png">

点击回车，你就可以看到下面画面，请在输入框中输入设备端提示的密码信息。

<img width="366" alt="image" src="https://user-images.githubusercontent.com/20899121/158551865-ac0108bb-adf8-4b6b-b5b2-b1490fbe939d.png">

最后点击OK按键，你就可以看到远程设备的画面并可以对它进行操作了。

<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158551923-8371b513-ccc4-43a4-884e-e4b7a301eb3b.png">

如果你需要跨网络的VNC远程桌面，推荐使用我们的AppHub远程设备管理方案，在该方案中，提供了基于web的远程桌面方案，在远程设备上，只要通过浏览器，就可以远程访问Android系统，详细请参考第四章介绍。

## 3.5屏幕异常检测
在生活中我们经常见到很多无人值守的动态播放动画的广告机。但是你有没有遇到这种问题，就是广告机死机了或者广告画面卡住了。设备管理者不可能实时盯着每台设备来判断广告机是否正常工作，视频广告是否还在实时正常播放，所以出现问题之后会很难立即发现，即使有人上报故障后，也能难第一时间解决问题，通常也需要跑到现象进行处理。但是如果设备安装了我们的屏幕异常检测应用就很容发现这种问题，并且结合AppHub功能，就可以远程将问题解决掉。
我们的屏幕异常检测应用可以通过抓取设备画面然后进行算法比较来辨别出设备播放的视频是否还在正常继续播放。如果发现播放异常就会将异常信息报告到AppHub Server或者AppHub手机应用，这样工作人员就很容易第一时间获取到设备动画播放异常的事件，然后就可以通过AppHub Server在远程查看问题原因，远程就可以将问题解决掉。
该屏幕异常检测方案开放整合接口，也可以跟客户的解决方案进行整合。在客户方案中实现屏幕异常检测功能。
关于AppHub远程设备管理，请参考第四章节。

## 3.6串口测试工具
在工业设备中经常离不开串口，我们见到的工业产品也都会包含串口接口。在Windows/Linux系统下会有很多非常好用的串口工具方便我们去使用设备的串口。但是在Android系统中我们很少遇到这样的App，所以对Android设备的串口使用起来会很不方便。针对这个问题我们开发了一款可以在Android系统下运行的串口工具，来方便客户对Android设备的串口应用和测试。
工具分为两种工作模式，一种是通用的串口通信模式，一种的Loopback自测模式，这个在App的UI中进行选择。下面是App的主界面：
<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158552075-d97ca61f-3c79-4f9f-b162-149d0fafb677.png">

用户可以在COM Port栏位来选择想要操控的串口节点，可以在Baud Rate栏位选择发送和接收数据时波特率，然后再通过单选框中的Common, Loopback来选择app的工作模式。当前画面是Common工作模式，该模式主要用户串口的通信。在该工作模式下，用户需要将设备的串口与其他设备的串口连接起来，并且设备相同的波特率，然后点击Open按键就可以打开串口并于对方设备串口建立连接。然后就可以在Receive Windows窗口接收到对方串口发送过来的数据。并且也可以在Send Windows窗口写下自己需要发送的数据然后通过点击Send按键将数据通过串口发送到对方。如果需要重新写数据则点击Clean按键可以清除Send Windows中的内容。
下面是画面是LoopBack工作模式，该模式主要用于对当前设备的串口进行自测，来检测当前设备的串口功能是否正常。在该工作模式下，需要将需要测试的串口先接入LoopBack（即将设备串口的Rx和Tx对接）。然后选择COM Port和Baud Rate，接着点击Open按键打开串口，最后点击Start Loopback Test 按键开始测试。在画面中会显示发送数据字据节数，接收数据字节数，丢失数据字节数，和损坏数据字节数。如果Lost Bytes和Corrupted Bytes的计数不为零说明接发数据存在问题。
<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552150-e005b1de-c744-4c95-8261-7f05d82e4952.png">


## 3.7设备异常检测工具
可在应用现场，一键检测CPU负载,内存使用情况，网络，外设，Apps等系统状态信息，帮助客人快速定位问题，同时可以导出检测日志，发送给专业人员进行分析。
从下图，可以快速了解系统检测结果，右侧显示红色，表示该检测项出现问题：

<img width="457" alt="image" src="https://user-images.githubusercontent.com/20899121/158552214-bb4ecc09-e593-4261-8b75-f60f73f32f49.png">

对于system选项，点击可以查看系统的详细信息，比如当前CPU负载，内存使用情况，以及系统版本等一些系统系统信息。

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552245-672d3fed-18ca-49ca-b9dd-a05469f05166.png">

关于网络信息，可以显示网络的基本情况，包括IP地址，MAC地址，连接状态等等。

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552296-9e352f52-dc7f-4543-b2fb-7811005305c2.png">

关于Peripherals周边的检测，可以检测USB外设的相关连接情况。
在App页面，可以检测每个APP当前的运行情况，CPU和内存的占用情况等信息。

<img width="457" alt="image" src="https://user-images.githubusercontent.com/20899121/158552377-51ee71e1-de52-4f03-a230-afed8a9df3b6.png">

该异常检测工具还提供检测规则的设定，设定检测规则后，若有异常，会有警告信息：
CPU,内存，网络等检测规则设定如下图：

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552442-123016e8-eee6-4f2d-a4ff-06731ebc26f0.png">

外设，App应用检测规则设定如下图，可以设定需要监控的USB外设和App应用，当外设断开或APP停止时，会发生报警信息。

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552510-6b2fd24c-5bce-4a77-b275-09aab1fe3a7f.png">

后续会持续完善，将异常事件和log上传FTP，或者发送邮件到管理员邮箱等。

# 4.研华工业Android设备云边协同解决方案
工业Android系统和手机等消费电子类产品不同，在物联网的今天，通常是很多设备和云端解决方案，功能组成整体解决方案。所有远程设备管理，OTA，数据上云等解决方案，也有较多的需求，接下来，我们介绍Android设备云边协同的相关方案AppHub，不过这里要特别说明一下，云端方案不是免费的，是需要收费的，通过研华Marketplace进行购买。
## 4.1 Android远程设备管理系统AppHub
研华提供WISE-IoTSuite/AppHub（后面简称AppHub）远程设备和系统管理方案，支持远程管理Windows，Linux和Android系统。不过这里只谈Android相关。
<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552659-e6343795-1bcd-409e-b6d9-9c1988ef6646.png">

针对Android设备，AppHub可以帮助客户远程管理Android设备，提升运维效率，提高生产力， 让你可以一站式远程管理和配置Android设备。详细请参考WISE-IoTSuite/AppHub文档，主要有如下功能：
* 零接触设备上云
    -   扫码注册
    -   导入配置文件和连线信息

* 支持设备分组和批量操作
    -   设备分组
    -   批量设定，控制，OTA

* 远程应用管理和OTA
    -   应用程序远程打开和关闭
    -   应用程序黑白名单设定
    -   应用程序远程禁止和使能
    -   应用程序远程安装，卸载，升级

* 远程Android系统升级
    -   Android系统的远程升级

* 远程设备状态实时监控
    -   CPU，内存，硬盘，电池等状态远程监控
    -   应用运行状态的远程监控
    -   USB外设状态的远程监控
    -   远程设备参数设定
    -   远程定时关机和重启
    -   Dashboard总体监控设备状态

* 异常报警和定位
    -   软硬件状态异常报警
    -   手机端接收报警信息
    -   报警阈值自设定
    -   异常自动定位
    -   系统日志远程抓取

* Kiosk模式设定
    -   设置应用开机自动全屏运行
    -   浏览器Kiosk模式运行，并访问设定页面
    -   退出模式密码保护

* 企业级安全远程设定
    -   密码规则设定，锁屏安全设定
    -   禁用USB设备，摄像头
    -   禁止截屏
    -   阻止外部数据传输
    -   WIFI白名单和密码管理
    -   禁止卸载，安装应用

* 基于web的远程桌面
    -   远程桌面直接操控设备
    -   支持内网穿透访问

* 基于地图的设备定位
    -   支持地图显示设备位置<br>
    -   支持问题设备在地图中的位置标识

AppHub管理软件，基于浏览器访问，通过浏览器，就可以实现对Android设备的远程管理，其主界面如下：
<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158569541-13150f19-9c59-4d06-9236-7bb2d57f33e7.png">
AppHub解决方案可以从在线购买和激活：
WISE-PaaS工业云部署：WISE-PaaS 公有云官网
客户私有部署：研华工业云市场
AppHub也提供二次开发支持，目前已有多个研华内部团队，基于AppHub，在二次开发适合特定场景的远程设备管理方案，或者和他们自己团队的SRP方案进行整合。
AppHub是研华WISE-Core团队开发的设备管理方案，另外，研华EIOT，SIOT事业群，也有开发DeviceOn设备管理方案，同样也支持Android设备管理，和AppHub各有特色，有需要的，也可以进一步跟相关PM去了解，我这里就不详细介绍了。

## 4.2 Android应用商店方案AppHub Repo
研华提供WISE-IoTSuite/AppHub Repo(后面简称AppHub Repo)私有应用软件仓库方案，可以管理Windows，Linux和Android平台的各种软件包。
AppHub Repo可以作为Android软件应用商店使用，管理员可以通过后台管理界面上传应用，OS更新包等到软件应用商店。应用商店可以对软件进行存储和版本管理。上传操作简单说明如下：

<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158569754-e2060691-5927-406c-b836-6613c040c0dc.png">

在这个管理后台，就可以实现Android应用的上传，下载，和应用的展示。详细使用方法可以参考AppHub使用手册。
同时，AppHub Repo并提供了API，方便第三方进行整合，通过API，可以查询查询应用商店中的软件及其版本信息，也可以进行下载等操作。
同时，我们基于AppHub Repo，就有开发对应的应用商店客户端，远程OTA方案等方案，所以，通过研华的应用商店方案，我们可以：
* 在设备端，也有提供应用商店的客户端软件，通过客户端软件，可以在设备端进行软件更新和安装。
* 结合AppHub Manager管理可以，可以进行远程应用推送和OTA更新更新，并支持批量操作。
* 结合安全策略设定，可以让AppHub Repo作为设备唯一软件安装源，使设备更加安全。
* AppHub Repo还可以作为一个Android软件产品的发布平台，可以将新的应用，Image发布到该平台，客户可以订阅相应的产品，当上传新版本时，客户可以自动收到更新通知。
同样AppHub Repo也提供客制化支持。

## 4.3数据上云和云边协同开放架构
研华基于WISE-IoTSuite/AppHub，发展出云边协同的数据通路，并开放二次开放接口，通过AppHub开放插件机制和云端API，可以快速沟通Android系统端到云解决方案。根据业务逻辑，快速开发插件，实现数据上云，AppHub云端开放Restful API, 客户云端程序可以快速对接上云数据，实现Android设备上数据的采集，分析，并可以反向对设备进行控制。
目前这部分功能还在开发测试中，预计2022 Q1发布试用版，2022 Q2发布正式版。

# 5.研华工业Android成功案例
研华的工业Android方案已广泛应用于智慧零售，智慧医疗，车载，工业HMI等多种工业场景。下面是其中的几个应用案例：
## 5.1医院病房床头平板远程管理

<img width="445" alt="image" src="https://user-images.githubusercontent.com/20899121/158569920-33401083-746f-423a-86b1-691e4a2ec052.png">

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158569932-d7b57ebf-4645-4c55-bad8-370e9f3d79b4.png">

## 5.2数位广告设备管理和远程推播

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158570015-5d835adc-e696-443e-bb03-e365170d0f10.png">

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158570031-b23b2815-c59b-440e-8a2f-f60d04794366.png">


# 6.共创研华工业Android领先方案
基于上面的技术方案，研华以开放利他的态度，希望跟合作伙伴一起，通过共创模式推动Android的发展和在各产业的应用落地，让研华工业Android方案成为工业界Android的领先解决方案。<br>
如有相关需求，或希望进一步了解研华工业Android方案，欢迎联系我们：<br>
Email：jianfeng.dai@advantech.com.cn







