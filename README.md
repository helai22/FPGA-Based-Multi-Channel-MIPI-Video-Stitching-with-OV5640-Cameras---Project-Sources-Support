![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA实现多路MIPI视频拼接，基于OV5640摄像头，提供工程源码和技术支持</span>
===========================

# 1、创作背景
## FPGA实现MIPI视频解码现状

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；CSI-2属于协议层，依托代码，灵活性很高，方案很多；所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

本设计使用权电阻网络实现D-PHY功能；

D-PHY过后是协议层的CSI-2 RX解码，目前各大FPGA厂商几乎都有自己的IP核，当然，用户也可以自己用RTL实现CSI-2 RX解码；

本设计直接使用纯VHDL代码实现MIPI CSI-2 RX解码。

## FPGA实现图像缩放现状

图像处理方向是目前FPGA所有就业方向中需求量最大的一个，没有之一，而图像缩放又是FPGA图像就业方向的必备基础技能，也没有之一，足见FPGA图像缩放的含金量。

目前市面上主流的FPGA图像缩放方案如下：

1：基于Xilinx的HLS方案

该方案实现极其简单，直接使用c++语言几行代码即可实现，这也是软件开发人员最喜欢的方式，依赖于Xilinx的HLS工具，可将c++软件代码综合为RTL硬件描述语言，设计人员无需关心复杂的时序和逻辑，也不需要懂FPGA，工具自动帮你生成verilog代码；

但HLS综合生成的verilog模块时序较差、资源消耗较多，且一般要生成自定义IP核，需要配合vitis进行配置，使用的灵活性较差，且HLS方案仅限于Xilinx自家的FPGA平台使用，无法跨平台移植，使用单位较为有限。

2：非纯Verilog方案

该方案大部分大量采用FIFO、RAM、乘法器、除法器等IP核，功能上没有问题，时序和资源也没问题，但移植性较差，很多IP核在不同厂家的开发工具中略有偏差，某个接口不适配，则很难顺利移植。

比如在Altera的FPGA中有专门的移位寄存器IP核，在Xilinx中就没有，在Xilinx很多专用型IP核在国产FPGA中也没有。

3：纯Verilog方案

也就是本博客的方案，该方案采用纯verilog代码实现，设计人员可根据需要随时修改代码进行调整，模块可在市面上所有FPGA厂家的的器件中自由移植运行。

该方案目前已被博主应用在Xilinx、Altera、紫光同创、安陆、高云等厂家的器件中，运行十分稳定可靠。

本方案使用Xilinx vivado Video Processing Subsystem IP Core实现MIPI视频实时图像缩放。

## FPGA实现多路视频拼接现状
目前主流的FPGA多路视频拼接方案有2种，如下：

HLS方案，使用C++代码快速实现功能，然后使用HLS方案转换为verilog硬件描述语言，最后封装为IP Core；优点是开发周期快，难度低，比如Xilinx提供了Video Mixer IP Core，其他厂商也有类似IP；缺点是移植性较差，基本只能在各自厂商的FPGA之间移植，时序也较差，资源消耗较多；

纯verilog方案，手写verilog多路视频缓存机制和内存读写仲裁机制代码；优点是可移植性好，纯源码，方便修改；缺点是开发难度高，周期长；

本设计使用 Xilinx vivado Video Mixer IP Core实现多路MIPI视频拼接；

## 工程概述
本设计基于Xilinx系列FPGA的开发板采集多路OV5640摄像头MIPI视频，做实时图像缩放拼接处理后转换为HDMI输出显示；

本设计所包含的Xilinx系列FPGA型号很丰富，从低端的Artix7到中端的Kintex7、Zynq7000，再到高端的UltraScale、UltraScale+等系列全都包含，D-PHY方案也从简单的全电阻网络方案到UltraScale自带的硬核D-PHY全包括；

本设计提供完整的、上板验证过的vivado工程源文件，并提供配套的PDF版本的原理图，您可直接进行项目移植；

适用于在校学生、研究生项目开发，或者在职工程师做项目开发，加速您的项目开发进度，缩短您的项目开发进度；

可应用于医疗、军工等行业的数字成像和图像传输领域；

FPGA采集OV5640摄像头的2Lane MIPI视频，OV5640摄像头配置为MIPI模式，RAW10数据格式，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；

调用Xilinx的MIPI CSI-2 RX Subsystem IP Core实现MIPI的CSI-2 RX功能，将MIPI视频解码后以AXIS视频流格式输出；

再调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能； 

再调用Xilinx的Gammer LUT IP Core实现伽马校正功能；

再调用Xilinx的Video Processing Subsystem IP Core实现实时图像缩放功能；

再调用Xilinx的Video Mixer IP Core实现多路视频拼接功能；

再调用Xilinx的VDMA IP实现图像三帧缓存功能；

再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；

最后调用纯verilog实现的HDMI转RGB模块将视频输出显示器显示；

整个工程调用MicroBlaze/Zynq软核做IP的配置，配置代码在Vitis SDK里以C语言软件代码的形式运行，所以整个工程包括FPGA逻辑设计和Vitis SDK软件设计两部分，需要具备FPGA和嵌入式C语言的综合能力；

针对目前市面上主流的FPGA，本Xilinx系列FPGA解码OV5640-MIPI视频方案一共移植了9套工程源码：

前4套工程采用MIPI CSI-2 RX Subsystem IP Core实现MIPI视频解码，详情如下

![](https://i-blog.csdnimg.cn/blog_migrate/cde32c668f37e967c784dc1e6aa7f757.png)

后5套工程采用纯VHDL代码实现MIPI视频解码，详情如下

![](https://i-blog.csdnimg.cn/blog_migrate/53a4076aa2f8aeeba06307ff10e4efa4.png)

现对上述9套工程源码做如下解释，方便读者理解：

工程源码1

FPGA开发板型号为Xilinx–Kintex7–xc7k325tffg900-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过MIPI CSI-2 RX Subsystem实现MIPI解码并输出AXI4-Stream视频流；

再将解码后的MIPI视频流复制为2份，以模拟2路输入视频，如果你有2个摄像头，可忽略这一步；

再经过Sensor Demosaic实现Bayer转RGB；

再经过Gammer LUT实现伽马校正；

再经过Video Processing Subsystem实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过Video Mixer实现2路视频拼接处理；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加2路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA多路MIPI视频拼接应用，需要运行MicroBlaze软核；

工程源码2

FPGA开发板型号为Xilinx–Kintex7–xc7k325tffg900-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过MIPI CSI-2 RX Subsystem实现MIPI解码并输出AXI4-Stream视频流；

再将解码后的MIPI视频流复制为4份，以模拟4路输入视频，如果你有4个摄像头，可忽略这一步；

再经过Sensor Demosaic实现Bayer转RGB；

再经过Gammer LUT实现伽马校正；

再经过Video Processing Subsystem实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过Video Mixer实现4路视频拼接处理；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加4路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA多路MIPI视频拼接应用，需要运行MicroBlaze软核；

工程源码3

FPGA开发板型号为Xilinx--Zynq7020--xc7z020clg400-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过MIPI CSI-2 RX Subsystem实现MIPI解码并输出AXI4-Stream视频流；

再将解码后的MIPI视频流复制为2份，以模拟2路输入视频，如果你有2个摄像头，可忽略这一步；

再经过Sensor Demosaic实现Bayer转RGB；

再经过Gammer LUT实现伽马校正；

再经过Video Processing Subsystem实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过Video Mixer实现2路视频拼接处理；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加2路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA多路MIPI视频拼接应用，需要运行Zynq软核；

工程源码4

FPGA开发板型号为Xilinx–Zynq7030–xc7z030ffg676-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过MIPI CSI-2 RX Subsystem实现MIPI解码并输出AXI4-Stream视频流；

再将解码后的MIPI视频流复制为4份，以模拟4路输入视频，如果你有4个摄像头，可忽略这一步；

再经过Sensor Demosaic实现Bayer转RGB；

再经过Gammer LUT实现伽马校正；

再经过Video Processing Subsystem实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过Video Mixer实现4路视频拼接处理；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加4路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA多路MIPI视频拼接应用，需要运行Zynq软核；

工程源码5

FPGA开发板型号为Xilinx–Artix7–xc7a100tfgg484-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再将解码后的MIPI视频流复制为2份，以模拟2路输入视频，如果你有2个摄像头，可忽略这一步；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过HLS方案的、自研的图像缩放IP Core实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加2路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA的MIPI解码后的图像缩放应用，需要运行MicroBlaze软核；

工程源码6

FPGA开发板型号为Xilinx–Kintex7–xc7k325tffg900-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再将解码后的MIPI视频流复制为2份，以模拟2路输入视频，如果你有2个摄像头，可忽略这一步；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过HLS方案的、自研的图像缩放IP Core实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加2路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA的MIPI解码后的图像缩放应用，需要运行MicroBlaze软核；

工程源码7

FPGA开发板型号为Xilinx–Kintex7–xc7k325tffg900-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再将解码后的MIPI视频流复制为4份，以模拟2路输入视频，如果你有4个摄像头，可忽略这一步；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过HLS方案的、自研的图像缩放IP Core实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加4路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA的MIPI解码后的图像缩放应用，需要运行MicroBlaze软核；

工程源码8

FPGA开发板型号为Xilinx–Zynq7030–xc7z030ffg676-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再将解码后的MIPI视频流复制为2份，以模拟2路输入视频，如果你有2个摄像头，可忽略这一步；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过HLS方案的、自研的图像缩放IP Core实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加2路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA的MIPI解码后的图像缩放应用，需要运行Zynq软核；

工程源码9

FPGA开发板型号为Xilinx–Zynq7030–xc7z030ffg676-2；

输入视频为OV5640摄像头，MIPI模式，2 Line，RAW10输出像素，分辨率配置为1280x720@60Hz；

经过VHDL实现的MIPI-DPHY IP核实现MIPI协议物理层解串和通道绑定融合功能；

再经过VHDL实现的MIPI-CSI2-RX IP核实现MIPI协议层解析功能；

再将解码后的MIPI视频流复制为4份，以模拟2路输入视频，如果你有4个摄像头，可忽略这一步；

再经过VHDL实现的RAW转RGB IP核实现WAR10数据到RGB数据的转换；

再经过VHDL实现的伽马校正 IP核实现伽马校正功能；

再经过HLS方案的、自研的图像缩放IP Core实现图像缩放，将原始视频从1280x720缩放为960x540；

再经过VDMA实现视频三帧缓存，图像缓存介质为DDR3；

最后视频以HDMI接口输出，输出分辨率为在1920x1080黑色背景下叠加4路缩放拼接后的视频；

该方案适用于Xilinx 7系列FPGA的MIPI解码后的图像缩放应用，需要运行Zynq软核；

## 免责声明
本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐
## 我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目
其实一直有朋友反馈，说我的博客文章太多了，看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。以下是博客地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/article/details/136248861)

## 我这里已有的 MIPI 编解码方案
我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码；

既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，还有国产FPGA的MIPI解码方案；

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看；

专栏地址如下：

[点击直接前往](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

## 我这里已有的FPGA图像缩放方案
我的主页目前有FPGA图像缩放专栏，改专栏收录了我目前手里已有的FPGA图像缩放方案；

从实现方式分类有基于HSL实现的图像缩放、基于纯verilog代码实现的图像缩放；从应用上分为单路视频图像缩放、多路视频图像缩放、多路视频图像缩放拼接；

从输入视频分类可分为OV5640摄像头视频缩放、SDI视频缩放、MIPI视频缩放等等；

以下是专栏地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/category_12436811.html?spm=1001.2014.3001.5482)

## FPGA视频拼接叠加融合方案推荐
我的主页目前有FPGA视频拼接叠加融合专栏，改专栏收录了我目前手里已有的FPGA视频拼接叠加融合方案，从实现方式分类有基于HSL实现的视频拼接、基于纯verilog代码实现的视频拼接；从应用上分为单路、2路、3路、4路、8路、16路视频拼接；视频缩放+拼接；视频融合叠加；

从输入视频分类可分为OV5640摄像头视频拼接、SDI视频拼接、CameraLink视频拼接等等；以下是专栏地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/category_12439062.html?spm=1001.2014.3001.5482)

# 3、详细设计方案

## 设计原理框图
采用MIPI CSI-2 RX Subsystem IP Core实现MIPI视频解码工程的设计原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/75a7280a880e314f3b74f3c663dc47cd.png)

采用纯VHDL代码实现MIPI视频解码工程的设计原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/df4076caebbb20dda656ec968f90f10f.png)


## OV5640及其配置
输入视频采用廉价的OV5640摄像头模组，配置为MIPI模式，2 Lane，数据格式为RAW10，线速率为1000Mbps，视频分辨率为1280X720，一个时钟一个像素，OV5640需要SCCB总线配置才能运行，该总线等价于I2C总线，纯FPGA的工程调用AXI-GPIO模拟I2C；

利用Vitis软件配置OV5640；Zynq的工程使用PS端自带的i2c片内外资源，利用Vitis软件配置OV5640，配置部分代码有C语言实现；

具体参考Vitis程序；

## MIPI-DPHY硬件权电阻方案
使用Xilinx官方推荐的权电阻硬件方案将输入的差分MIPI对恢复HS和PL，原理图部分截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

注意：权电阻方案只在低速率的MIPI模式下可用，高速率的MIPI请用专用芯片实现，比如MC20001，MC系列这种方案可以支持到2Gbps/Lane速率以上，只要FPGA的IO速率够用；

## MIPI CSI-2 RX Subsystem
调用Xilinx的MIPI CSI-2 RX Subsystem IP实现MIPI CSI-2 RX功能，该IP由Xilinx免费提供，将MIPI视频解码后以AXIS视频流格式输出；该IP不需要额外的SDK软件配置，调用和配置如下：

![](https://i-blog.csdnimg.cn/blog_migrate/57ad6a4762c70e8d6828f5db05a6ff40.png)
![](https://i-blog.csdnimg.cn/blog_migrate/072e6bcf1f431e603bd88b8ae0db186f.png)

由于调用了Xilinx的MIPI CSI-2 RX Subsystem IP核，所以性能上就取决于你的FPGA型号，理论上FPGA越高端，支持的IO线速率或者GT高速接口线速率就越高，就能跑速率更高的MIPI视频；

该IP适应性极强，支持的MIPI相机性能参数如下：

![](https://i-blog.csdnimg.cn/blog_migrate/07b6b260ff74df2b4705229ae57ae953.png)
![](https://i-blog.csdnimg.cn/blog_migrate/3ed3deef28cfcbb2ba8d2feed2fe9294.png)

并且，在越高端的FPGA型号上，该IP支持的高端性能也越多；

由于调用了Xilinx的MIPI CSI-2 RX Subsystem IP核，NIPI视频解码的稳定性很好，且使用及其简单，缺点是看不到源码，出了问题后不好排查，只能在输入输出接口添加ila进行逐级追踪；

本方案使用的FPGA型号为Xilinx zynq 7000系列，属于中端FPGA的MIPI解码应用，再小型的Artix7-35T或者Spartan7、Spartan6等就已经不能使用MIPI CSI-2 RX Subsystem了；

以工程源码3为例，MIPI CSI-2 RX Subsystem占用逻辑资源如下：

![](https://i-blog.csdnimg.cn/blog_migrate/3a5eae44fe97d8c77a1209ebd58234ee.png)

## Sensor Demosaic图像格式转换

调用Xilinx的Sensor Demosaic IP实现RAM转RGB功能，该IP通过Vitis的C代码软件配置，Sensor Demosaic调用和C代码软件配置代码截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/e08749da1ca889d89943266c4cc14c6f.png)
![](https://i-blog.csdnimg.cn/blog_migrate/6c3f42b2a339f7ec87e62bb08859e710.png)

## Gammer LUT伽马校正
调用Xilinx的Gammer LUT IP实现伽马校正功能，该IP通过Vitis的C代码软件配置，Gammer LUT调用和C代码软件配置代码截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/1f1bfd5dc6527cd78e3f32a78a9d39de.png)
![](https://i-blog.csdnimg.cn/blog_migrate/b5223fe09d7a26b6af555a4c8b4d0c1e.png)

## Video Processing Subsystem 介绍
由于工程所用到的IP都是常用IP，所以这里重点介绍一下Video Processing Subsystem；

Video Processing Subsystem有缩放、去隔行、颜色空间转换等功能，这里仅使用图像缩放功能；其特点如下：

优点1：适用于Xilinx所有系列的FPGA器件和所有的Vivado版本；

优点2：支持最大分辨率：8K，即可以处理高达8K的视频；

优点3：输入视频格式：AXI4-Stream，方便对接Xilinx图像处理套路的相关IP；

优点4：输出视频格式：AXI4-Stream，方便对接Xilinx图像处理套路的相关IP；

优点5：模块占用的FPGA逻辑资源更小，相比于自己写的HLS图像缩放而言，官方的Video Processing Subsystem资源占用大约减小30%左右，且更高效：

注意！！！！

缺点1：需要SDK软件配置，其本质为通过AXI_Lite 做寄存器配置，设计难度现对复杂，对新手小白不太友好；

缺点2：Xilinx官方提供的Video Processing Subsystem IAP并不能实现任意尺寸的图像缩放，只能在IAP中视频分辨率查找表范围内进行缩放操作，如果想要实现自定义任意尺寸缩放，需要修改Xilinx官方提供的API源代码，对新手小白不太友好；

有此类需求的朋友可以联系博主，提供私人定制服务，也就是我帮你修改Xilinx官方提供的API源代码，以实现自定义任意尺寸缩放操作；

Video Processing Subsystem逻辑资源如下，请谨慎评估你的FPGA资源情况；

![](https://i-blog.csdnimg.cn/blog_migrate/bcb206fa34d38b864608b43fca7a0114.png)

Video Processing Subsystem IP配置如下：这里配置为双线性插值图像缩放算法；

![](https://i-blog.csdnimg.cn/blog_migrate/0405b20fccab2475c9b01191ff1656b9.png)
![](https://i-blog.csdnimg.cn/blog_migrate/7f7465c62b06b9e992c80a74acbfca58.png)

## VDMA图像缓存
调用Xilinx的VDMA IP实现图像三帧缓存功能，该IP通过Vitis的C代码软件配置；VDMA调用和C代码软件配置代码截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)

## Video Mixer介绍
这里重点介绍一下Video Mixer IP；

支持最大分辨率：8K，即可以处理高达8K的视频；

支持最多16层视频拼接叠加，即最多可拼接16路视频；

输入视频格式：AXI4-Stream；

输出视频格式：AXI4-Stream；

需要SDK软件配置，其本质为通过AXI_Lite 做寄存器配置；

提供自定义的配置API，通过调用该库函数即可轻松使用，具体参考SDK代码；

模块占用的FPGA逻辑资源更小，相比于自己写的HLS视频拼接而言，官方的Video Mixer资源占用大约减小30%左右，且更高效：

以工程源码3的2路视频拼接为例，Video Mixer逻辑资源如下，请谨慎评估你的FPGA资源情况；

![](https://i-blog.csdnimg.cn/blog_migrate/875010d3d8aac229a9bdb3ad44d13530.png)

## AXI4-Stream toVideo Out
再调用Xilinx的Video Timing Controller和AXI4-Stream toVideo Out IP实现视频流从AXI4-Stream到VGA时序的转换；

Video Timing Controller配置为1920x1080@60Hz，输出分辨率为在1920x1080黑色背景下叠加的缩放后的视频；

这两个IP不需要软件配置；Video Timing Controller和AXI4-Stream toVideo Out调用截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/093874d00453f63849eca16d047e3657.png)

## HDMI输出
最后用纯verilog实现的HDMI发送模块将视频输出显示器显示，该IP最大输出分辨率只支持1920*1080@60Hz；

IP调用截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5360f52293e5197590656ec969a9274b.png)

## 工程源码架构
该工程由vivado Block Design设计和SDK软件设计构成；

vivado Block Design设计主要是MIPI解码、ISP处理、图像缓存、图像输出等逻辑部分设计；

SDK软件设计主要是对Block Design设计中使用到的各种IP进行初始化和配置；

vivado Block Design设计架构如下：

![](https://i-blog.csdnimg.cn/blog_migrate/d24bb54f0b2cb3a9850582636dad2564.png)

综合后的工程代码架构如下：

![](https://i-blog.csdnimg.cn/blog_migrate/8a591b98740764863ef47cef73f89d48.png)

Vitis SDK C语言软件是为了配置FPGA调用的IP，用VItis打开即可查看，代码内容如下：

![](https://i-blog.csdnimg.cn/blog_migrate/c4c473bb8021659fdcabd14ab9b9e6cc.png)

由于工程中用到了HLS生成的IP，Sensor Demosaic和Gammer LUT，可能会出现综合编译失败，或者警告后在Vitis SDK里找不到设备ID等情况，此时需要更改电脑系统时间或者打上官方补丁解决这件事情，具体方法参考这位大佬博文：

[直接点击前往](https://blog.csdn.net/qq_45862617/article/details/122854613?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169988671016800215086158%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169988671016800215086158&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-122854613-null-null.142%5Ev96%5Epc_search_result_base9&utm_term=hls%E7%BB%BC%E5%90%88%E5%A4%B1%E8%B4%A5&spm=1018.2226.3001.4187)

# 5、vivado工程1介绍-2路视频拼接
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加2路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：Video Processing Subsystem IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，2路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5e4f64a94f0b2c389f34581e948575ae.png)

# 6、vivado工程2介绍-4路视频拼接
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加4路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：Video Processing Subsystem IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，4路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/0ee2980f573fd76a0ee67051b645bd64.png)

# 7、vivado工程3介绍-2路视频拼接
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加2路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：Video Processing Subsystem IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，2路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/dccff8e1d1c0b90f69b5887f10b78f02.png)

# 8、vivado工程4介绍-4路视频拼接
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2022.2；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加4路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案；

MIPI-CSI-2-RX方案：Xilinx vivado MIPI CSI-2 RX Subsystem IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：Video Processing Subsystem IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，4路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/d807e3e7c15ee2f807ac28888468ab21.png)

# 9、vivado工程5介绍-2路视频拼接
开发板FPGA型号：Xilinx–Artix7–xc7a100tfgg484-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加2路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：自研HLS方案，已封装为自定义IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，2路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下

![](https://i-blog.csdnimg.cn/blog_migrate/8a50901629c68994f946a535cdd4bc37.png)

# 10、vivado工程6介绍-2路视频拼接
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加2路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：自研HLS方案，已封装为自定义IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，2路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下

![](https://i-blog.csdnimg.cn/blog_migrate/10df691a2d8ae8307ce2351b80c5bc89.png)

# 11、vivado工程7介绍-4路视频拼接
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加4路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：自研HLS方案，已封装为自定义IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，4路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下

![](https://i-blog.csdnimg.cn/blog_migrate/eb71de9b466110767e47b30490e5b153.png)

# 12、vivado工程8介绍-2路视频拼接
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加2路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：自研HLS方案，已封装为自定义IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，2路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下

![](https://i-blog.csdnimg.cn/blog_migrate/817dcbc38c0b0ede6e293ea3ccc3705a.png)

# 13、vivado工程9介绍-4路视频拼接
开发板FPGA型号：Xilinx--Zynq7020--xc7z020clg400-2；

开发环境：Vivado2019.1；

输入：OV5640摄像头--MIPI--2 Line--RAW10-1280x720@60Hz；

输出：HDMI ，分辨率1920x1080@60Hz下叠加4路拼接视频；

MIPI-D-PHY方案：硬件全电阻网络方案，配合VHDL代码解析；

MIPI-CSI-2-RX方案：纯VHDL代码实现，已封装为自定义IP Core；

ISP图像处理：Bayer转RGB处理，伽马矫正处理，图像缩放，多路视频拼接；

图像缩放方案：自研HLS方案，已封装为自定义IP Core，1280x720缩放到960x540；

视频拼接方案：Video Mixer方案，4路视频拼接；

工程应用：Xilinx系列FPGA多路MIPI视频拼接应用；

工程代码架构请参考第3章节的《工程源码架构》小节内容；

工程的资源消耗和功耗如下

![](https://i-blog.csdnimg.cn/blog_migrate/d25b2c8b901ade06b6a19543b870c729.png)

# 14、工程移植说明
## vivado版本不一致处理
1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件-->另存为；但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3：如果你的vivado版本高于本工程vivado版本，解决如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

打开工程后会发现IP都被锁住了，如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理
如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

## 其他注意事项
1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 15、上板调试验证
## 准备工作
需要准备的器材如下：

FPGA开发板，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

MIPI-OV5640摄像头，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

HDMI显示器；

MIPI-OV5640摄像头与开发板连接如下：

![](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

然后上电并下载bit测试；

## 上板调试-视频演示
2路视频缩放拼接输出如下：

[点击前往观看](https://live.csdn.net/v/embed/393056)

4路视频缩放拼接输出如下：

[点击前往观看](https://live.csdn.net/v/embed/393057)

# 16、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

前4套工程采用MIPI CSI-2 RX Subsystem IP Core实现MIPI视频解码，网盘资料如下：

![](https://i-blog.csdnimg.cn/blog_migrate/8d4ac13f421f08b6fe92cb429e98e8f3.png)

后5套工程采用纯VHDL代码实现MIPI视频解码，网盘资料如下：

![](https://i-blog.csdnimg.cn/blog_migrate/c468351f807624e9bbbedb987cae781f.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=801270070422)

# 相关链接
本博主所有FPGA工程源码总目录-方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

本博主阿里巴巴旗下淘宝主页：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

<span id="en">FPGA-Based Multi-Channel MIPI Video Stitching with OV5640 Cameras -- Project Sources and Technical Support</span>
===========================

# 1. Background
## Current State of MIPI Video Decoding on FPGAs

MIPI video decoding consists of two parts: D-PHY and CSI-2. D-PHY is the physical layer, which depends on hardware and therefore offers limited flexibility and few implementation options; CSI-2 is the protocol layer, implemented in logic, which offers high flexibility and many possible architectures. Once the D-PHY is in place, MIPI CSI-2 decoding becomes highly flexible;

The first D-PHY option uses resources inside the FPGA. There is now a wide choice of FPGAs integrating a hardened MIPI D-PHY, including domestic devices from Gowin, Anlogic and Efinix; at Xilinx, only the high-end UltraScale families offer it. This option is simple to design but has a higher hardware cost;

The second option uses a dedicated D-PHY device such as the MC20901. It is likewise simple to design but carries a higher hardware cost;

The third option implements the D-PHY with a passive resistor network. Recommended by Xilinx as a simple, low-speed D-PHY solution, it is typically used for test and evaluation. Its advantages are a simple circuit and low hardware cost; its limitations are moderate performance and unsuitability for high-end applications;

This design uses the resistor network to implement the D-PHY function;

Beyond the D-PHY comes CSI-2 RX decoding at the protocol layer. Nearly every major FPGA vendor now offers its own IP core, although users may of course implement a CSI-2 RX decoder in RTL themselves;

This design implements MIPI CSI-2 RX decoding entirely in pure VHDL.

## Current State of FPGA-Based Image Scaling

Image processing is by far the most in-demand of all FPGA career tracks, and image scaling is the essential foundational skill within FPGA image processing -- a clear indication of the value of FPGA image scaling expertise.

The mainstream FPGA image scaling solutions available today are as follows:

1: Xilinx HLS-based solution

This solution is extremely simple to implement: a few lines of C++ code are sufficient, which is why software developers favor it. It relies on the Xilinx HLS tool to synthesize C++ software code into RTL hardware description, so designers need not deal with complex timing and logic and need no FPGA expertise -- the tool generates Verilog code automatically;

However, the Verilog modules produced by HLS synthesis have poorer timing and higher resource utilization, generally need to be packaged as custom IP cores, and must be configured together with Vitis, which limits flexibility. Moreover, the HLS approach is restricted to Xilinx's own FPGA platforms and cannot be ported across vendors, so its user base is rather limited.

2: Non-pure-Verilog solution

This approach makes extensive use of IP cores such as FIFOs, RAMs, multipliers and dividers. It is functionally correct and sound in timing and resource terms, but portability is poor: many IP cores differ slightly between vendors' development tools, and a single incompatible interface can make a port very difficult.

For example, Altera FPGAs offer a dedicated shift-register IP core that has no Xilinx counterpart, while many Xilinx-specific IP cores are absent from domestic FPGAs.

3: Pure-Verilog solution

This is the approach used in this blog: implemented in pure Verilog, the code can be modified at any time to suit the requirement, and the modules port freely across devices from every FPGA vendor on the market.

The author has deployed this solution on devices from Xilinx, Altera, Unigroup Pango, Anlogic and Gowin, where it runs stably and reliably.

This solution uses the Xilinx Vivado Video Processing Subsystem IP core to implement real-time scaling of MIPI video.

## Current State of FPGA-Based Multi-Channel Video Stitching
There are two mainstream FPGA-based multi-channel video stitching approaches, as follows:

The HLS approach implements the function quickly in C++, uses HLS to convert it into Verilog HDL, and finally packages it as an IP core. Its advantages are a short development cycle and low difficulty -- Xilinx, for example, provides the Video Mixer IP core and other vendors offer similar IPs; its drawbacks are poor portability (essentially limited to FPGAs from the same vendor), poorer timing and higher resource utilization;

The pure-Verilog approach hand-writes the Verilog code for multi-channel video buffering and memory read/write arbitration. Its advantages are good portability, full source code and easy modification; its drawbacks are high development difficulty and a long development cycle;

This design uses the Xilinx Vivado Video Mixer IP core to implement multi-channel MIPI video stitching;

## Project Overview
This design captures MIPI video from multiple OV5640 cameras on Xilinx FPGA development boards, applies real-time image scaling and stitching, and converts the result to HDMI output for display;

A wide range of Xilinx FPGA families is covered -- from the low-end Artix7 through the mid-range Kintex7 and Zynq7000 to the high-end UltraScale and UltraScale+ families -- and the D-PHY options cover everything from the simple all-resistor-network solution to the hardened D-PHY integrated in UltraScale devices;

Complete, board-validated Vivado project sources are provided together with the schematics in PDF format, so the design can be ported directly;

It is intended for undergraduate and postgraduate project work as well as for practicing engineers, accelerating development and shortening time-to-market;

Target applications include digital imaging and image transmission in the medical and defense industries;

The FPGA captures 2-lane MIPI video from the OV5640, which is configured for MIPI mode with RAW10 data format; its pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA;

The Xilinx MIPI CSI-2 RX Subsystem IP core implements the MIPI CSI-2 RX function and outputs the decoded MIPI video as an AXI4-Stream (AXIS) video stream;

The Xilinx Sensor Demosaic IP then performs Bayer/RAW-to-RGB conversion; 

The Xilinx Gamma LUT IP core then performs gamma correction;

The Xilinx Video Processing Subsystem IP core then implements real-time image scaling;

The Xilinx Video Mixer IP core then implements multi-channel video stitching;

The Xilinx VDMA IP then implements triple-frame buffering;

The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs then convert the video stream from AXI4-Stream to VGA timing;

Finally, a pure-Verilog HDMI TX module drives the video to a monitor;

A MicroBlaze soft processor or the Zynq PS configures the IP cores; the configuration code runs as C software in Vitis SDK, so the complete design comprises both FPGA logic design and Vitis SDK software design, requiring combined FPGA and embedded-C expertise;

For the mainstream FPGAs available today, this Xilinx OV5640-MIPI video decoding solution has been ported into nine complete project source releases:

The first four projects use the MIPI CSI-2 RX Subsystem IP core for MIPI video decoding, as detailed below

![Overview of the first four project variants (MIPI CSI-2 RX Subsystem)](./figures/fig01_projects_1_4_EN.png)

The remaining five projects use pure VHDL code for MIPI video decoding, as detailed below

![Overview of the remaining five project variants (pure-VHDL decoding)](./figures/fig02_projects_5_9_EN.png)

The nine project source releases listed above are explained below for clarity:

Project 1

The FPGA development board is a Xilinx--Kintex7--xc7k325tffg900-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The MIPI CSI-2 RX Subsystem decodes MIPI video and outputs an AXI4-Stream video stream;

The decoded MIPI video stream is then duplicated into two streams to emulate two input channels; if you have two cameras, this step can be skipped;

Sensor Demosaic then performs Bayer-to-RGB conversion;

The Gamma LUT then performs gamma correction;

The Video Processing Subsystem then performs image scaling, scaling the original video from 1280x720 to 960x540;

The Video Mixer then performs 2-channel video stitching;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the two scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets multi-channel MIPI video stitching on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 2

The FPGA development board is a Xilinx--Kintex7--xc7k325tffg900-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The MIPI CSI-2 RX Subsystem decodes MIPI video and outputs an AXI4-Stream video stream;

The decoded MIPI video stream is then duplicated into four streams to emulate four input channels; if you have four cameras, this step can be skipped;

Sensor Demosaic then performs Bayer-to-RGB conversion;

The Gamma LUT then performs gamma correction;

The Video Processing Subsystem then performs image scaling, scaling the original video from 1280x720 to 960x540;

The Video Mixer then performs 4-channel video stitching;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the four scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets multi-channel MIPI video stitching on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 3

The FPGA development board is a Xilinx--Zynq7020--xc7z020clg400-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The MIPI CSI-2 RX Subsystem decodes MIPI video and outputs an AXI4-Stream video stream;

The decoded MIPI video stream is then duplicated into two streams to emulate two input channels; if you have two cameras, this step can be skipped;

Sensor Demosaic then performs Bayer-to-RGB conversion;

The Gamma LUT then performs gamma correction;

The Video Processing Subsystem then performs image scaling, scaling the original video from 1280x720 to 960x540;

The Video Mixer then performs 2-channel video stitching;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the two scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets multi-channel MIPI video stitching on Xilinx 7-series FPGAs and requires the Zynq processing system (PS);

Project 4

The FPGA development board is a Xilinx--Zynq7030--xc7z030ffg676-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

The MIPI CSI-2 RX Subsystem decodes MIPI video and outputs an AXI4-Stream video stream;

The decoded MIPI video stream is then duplicated into four streams to emulate four input channels; if you have four cameras, this step can be skipped;

Sensor Demosaic then performs Bayer-to-RGB conversion;

The Gamma LUT then performs gamma correction;

The Video Processing Subsystem then performs image scaling, scaling the original video from 1280x720 to 960x540;

The Video Mixer then performs 4-channel video stitching;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the four scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets multi-channel MIPI video stitching on Xilinx 7-series FPGAs and requires the Zynq processing system (PS);

Project 5

The FPGA development board is a Xilinx--Artix7--xc7a100tfgg484-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

A VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

A VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The decoded MIPI video stream is then duplicated into two streams to emulate two input channels; if you have two cameras, this step can be skipped;

A VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

A VHDL-implemented gamma correction IP core then performs gamma correction;

A self-developed HLS-based image scaling IP core then performs image scaling, scaling the original video from 1280x720 to 960x540;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the two scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets image scaling after MIPI decoding on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 6

The FPGA development board is a Xilinx--Kintex7--xc7k325tffg900-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

A VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

A VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The decoded MIPI video stream is then duplicated into two streams to emulate two input channels; if you have two cameras, this step can be skipped;

A VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

A VHDL-implemented gamma correction IP core then performs gamma correction;

A self-developed HLS-based image scaling IP core then performs image scaling, scaling the original video from 1280x720 to 960x540;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the two scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets image scaling after MIPI decoding on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 7

The FPGA development board is a Xilinx--Kintex7--xc7k325tffg900-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

A VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

A VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The decoded MIPI video stream is then duplicated into four streams to emulate two input channels; if you have four cameras, this step can be skipped;

A VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

A VHDL-implemented gamma correction IP core then performs gamma correction;

A self-developed HLS-based image scaling IP core then performs image scaling, scaling the original video from 1280x720 to 960x540;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the four scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets image scaling after MIPI decoding on Xilinx 7-series FPGAs and requires a MicroBlaze soft processor;

Project 8

The FPGA development board is a Xilinx--Zynq7030--xc7z030ffg676-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

A VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

A VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The decoded MIPI video stream is then duplicated into two streams to emulate two input channels; if you have two cameras, this step can be skipped;

A VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

A VHDL-implemented gamma correction IP core then performs gamma correction;

A self-developed HLS-based image scaling IP core then performs image scaling, scaling the original video from 1280x720 to 960x540;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the two scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets image scaling after MIPI decoding on Xilinx 7-series FPGAs and requires the Zynq processing system (PS);

Project 9

The FPGA development board is a Xilinx--Zynq7030--xc7z030ffg676-2;

The input video comes from an OV5640 camera in MIPI mode, 2 lanes, RAW10 pixel output, configured for 1280x720@60Hz;

A VHDL-implemented MIPI-DPHY IP core performs physical-layer deserialization and lane alignment/merging of the MIPI protocol;

A VHDL-implemented MIPI-CSI2-RX IP core then parses the MIPI protocol layer;

The decoded MIPI video stream is then duplicated into four streams to emulate two input channels; if you have four cameras, this step can be skipped;

A VHDL-implemented RAW-to-RGB IP core then converts RAW10 data to RGB;

A VHDL-implemented gamma correction IP core then performs gamma correction;

A self-developed HLS-based image scaling IP core then performs image scaling, scaling the original video from 1280x720 to 960x540;

VDMA then implements triple-frame buffering, with DDR3 as the frame buffer memory;

Finally the video is output over HDMI, with the four scaled and stitched streams overlaid on a 1920x1080 black background;

This solution targets image scaling after MIPI decoding on Xilinx 7-series FPGAs and requires the Zynq processing system (PS);

## Disclaimer
This project and its source code consist partly of my own work and partly of material obtained from public sources (including CSDN, the Xilinx and Altera websites, and other open/free channels). If any original author considers this inappropriate, please contact me privately so that I can correct it;

Some module sources are reproduced from the above sources and remain the property of their original authors; please contact me for removal in the event of infringement;

Accordingly, this project and its source code are provided for the personal study and research of readers only. Any legal issues arising from commercial use by readers are the sole responsibility of the user and are unrelated to this blog or its author. Please use with care.

# 2. Related Solutions
## Master Index of All My FPGA Project Sources ---- Find the Project You Want Quickly
Readers have often told me that my blog has so many posts that it is hard to locate a specific project quickly. This post is therefore pinned as a master index listing all projects I currently offer, with a link to each article; it is updated continuously. Blog address:

[Go to the post](https://blog.csdn.net/qq_41667729/article/details/136248861)

## MIPI Encode/Decode Solutions Available Here
I offer a broad set of FPGA-based MIPI encode/decode solutions, mainly MIPI decoding: pure-VHDL MIPI decoding as well as decoding using official Xilinx IPs; 2-lane and 4-lane MIPI decoding; resolutions from 4K down to 720P;

MIPI decoding on Xilinx and Altera FPGAs, on Lattice FPGAs, and solutions on domestic FPGAs;

I have therefore created a dedicated column for MIPI encoding/decoding and collected all related posts there. Readers with project requirements or an interest in FPGA-based MIPI encoding/decoding are welcome to visit the column;

Column address:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

## FPGA Image Scaling Solutions Available Here
My homepage has a dedicated FPGA image scaling column that collects all FPGA image scaling solutions I currently offer;

By implementation approach, these include HLS-based image scaling and pure-Verilog image scaling; by application, single-channel video scaling, multi-channel video scaling, and multi-channel scaling with video stitching;

By input video source, they include OV5640 camera video scaling, SDI video scaling and MIPI video scaling, among others;

Column address:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12436811.html?spm=1001.2014.3001.5482)

## Recommended FPGA Video Stitching, Overlay and Blending Solutions
My homepage has a dedicated column on FPGA video stitching, overlay and blending, which collects all such solutions I currently offer. By implementation approach, these include HLS-based video stitching and pure-Verilog video stitching; by application, single-channel, 2-channel, 3-channel, 4-channel, 8-channel and 16-channel video stitching, video scaling plus stitching, and video blending/overlay;

By input video source, they include OV5640 camera video stitching, SDI video stitching and CameraLink video stitching, among others. Column address:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12439062.html?spm=1001.2014.3001.5482)

# 3. Detailed Design

## Design Block Diagram
The design block diagram of the projects using the MIPI CSI-2 RX Subsystem IP core for MIPI video decoding is shown below:

![Design block diagram: MIPI CSI-2 RX Subsystem decoding solution](./figures/fig03_block_csi2_EN.png)

The design block diagram of the projects using pure VHDL code for MIPI video decoding is shown below:

![Design block diagram: pure-VHDL decoding solution](./figures/fig04_block_vhdl_EN.png)

## OV5640 and Its Configuration
The input video uses a low-cost OV5640 camera module configured for MIPI mode, 2 lanes, RAW10 data format, 1000 Mbps lane rate, 1280x720 video resolution and one pixel per clock. The OV5640 requires configuration over the SCCB bus, which is equivalent to I2C; the pure-FPGA projects use AXI GPIO to emulate I2C;

Vitis software configures the OV5640; the Zynq projects use the on-chip I2C peripheral of the PS, with the OV5640 configured by Vitis software, and part of the configuration code implemented in C;

Refer to the Vitis application for details;

## MIPI D-PHY Hardware Resistor-Network Solution
The Xilinx-recommended resistor-network hardware solution recovers the HS and LP (low-power) signals from the incoming differential MIPI pairs; a schematic excerpt is shown below:

![Schematic excerpt of the resistor-network D-PHY solution](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

Note: the resistor-network solution is usable only in low-speed MIPI modes. For high-speed MIPI, use a dedicated device such as the MC20001; the MC series supports lane rates above 2 Gbps/lane, provided the FPGA I/Os can handle the rate;

## MIPI CSI-2 RX Subsystem
The Xilinx MIPI CSI-2 RX Subsystem IP implements the MIPI CSI-2 RX function. Provided free of charge by Xilinx, it decodes MIPI video and outputs an AXI4-Stream (AXIS) video stream; no additional SDK software configuration is required. Its instantiation and configuration are shown below:

![MIPI CSI-2 RX Subsystem IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/57ad6a4762c70e8d6828f5db05a6ff40.png)
![MIPI CSI-2 RX Subsystem IP configuration](https://i-blog.csdnimg.cn/blog_migrate/072e6bcf1f431e603bd88b8ae0db186f.png)

Since the Xilinx MIPI CSI-2 RX Subsystem IP core is used, performance depends on your FPGA part: in principle, the higher-end the FPGA, the higher the supported I/O or GT transceiver lane rate, and thus the higher the MIPI video rate that can be handled;

This IP is highly adaptable; the supported MIPI camera performance parameters are as follows:

![Supported MIPI camera parameters (part 1)](https://i-blog.csdnimg.cn/blog_migrate/07b6b260ff74df2b4705229ae57ae953.png)
![Supported MIPI camera parameters (part 2)](https://i-blog.csdnimg.cn/blog_migrate/3ed3deef28cfcbb2ba8d2feed2fe9294.png)

Moreover, the higher-end the FPGA part, the more high-end features the IP supports;

With the Xilinx MIPI CSI-2 RX Subsystem IP core, MIPI video decoding is very stable and extremely simple to use; the drawback is that the source code is not visible, so faults are hard to trace -- debug is limited to inserting ILAs at the input and output interfaces for stage-by-stage tracing;

The FPGA used in this solution is a Xilinx Zynq 7000 series device, a mid-range MIPI decoding application; smaller parts such as the Artix7-35T, Spartan7 and Spartan6 can no longer use the MIPI CSI-2 RX Subsystem;

Taking Project 3 as an example, the logic resource utilization of the MIPI CSI-2 RX Subsystem is shown below:

![MIPI CSI-2 RX Subsystem resource utilization](https://i-blog.csdnimg.cn/blog_migrate/3a5eae44fe97d8c77a1209ebd58234ee.png)

## Sensor Demosaic (Image Format Conversion)

The Xilinx Sensor Demosaic IP performs Bayer/RAW-to-RGB conversion and is configured by C code in Vitis; the Sensor Demosaic instantiation and C configuration code are shown below:

![Sensor Demosaic IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/e08749da1ca889d89943266c4cc14c6f.png)
![Sensor Demosaic C configuration code](https://i-blog.csdnimg.cn/blog_migrate/6c3f42b2a339f7ec87e62bb08859e710.png)

## Gamma LUT (Gamma Correction)
The Xilinx Gamma LUT IP performs gamma correction and is configured by C code in Vitis; the Gamma LUT instantiation and C configuration code are shown below:

![Gamma LUT IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/1f1bfd5dc6527cd78e3f32a78a9d39de.png)
![Gamma LUT C configuration code](https://i-blog.csdnimg.cn/blog_migrate/b5223fe09d7a26b6af555a4c8b4d0c1e.png)

## Video Processing Subsystem
Since all the other IP cores used in this project are standard ones, the focus here is on the Video Processing Subsystem;

The Video Processing Subsystem provides scaling, deinterlacing, color-space conversion and other functions; only the image scaling function is used here. Its characteristics are as follows:

Advantage 1: Applicable to all Xilinx FPGA families and all Vivado versions;

Advantage 2: Supports a maximum resolution of 8K, i.e. it can process video up to 8K;

Advantage 3: Input video format is AXI4-Stream, which interfaces easily with the Xilinx image-processing IP ecosystem;

Advantage 4: Output video format is AXI4-Stream, which interfaces easily with the Xilinx image-processing IP ecosystem;

Advantage 5: Lower FPGA logic resource utilization: compared with a self-written HLS image scaler, the official Video Processing Subsystem uses roughly 30% fewer resources and is more efficient:

Note!!!!

Drawback 1: SDK software configuration is required -- essentially register configuration over AXI Lite -- which makes the design relatively complex and unfriendly to beginners;

Drawback 2: The official Xilinx Video Processing Subsystem API cannot scale to arbitrary dimensions; scaling is limited to the resolutions in the API's video resolution lookup table. Custom arbitrary-size scaling requires modifying the official Xilinx API source code, which is unfriendly to beginners;

Readers with such requirements may contact me for a private customization service, i.e. I modify the official Xilinx API source code for you to implement custom arbitrary-size scaling;

The logic resource utilization of the Video Processing Subsystem is shown below; please assess your FPGA resources carefully;

![Video Processing Subsystem logic resource utilization](https://i-blog.csdnimg.cn/blog_migrate/bcb206fa34d38b864608b43fca7a0114.png)

The Video Processing Subsystem IP configuration is shown below; bilinear interpolation is selected as the image scaling algorithm:

![Video Processing Subsystem IP configuration (part 1)](https://i-blog.csdnimg.cn/blog_migrate/0405b20fccab2475c9b01191ff1656b9.png)
![Video Processing Subsystem IP configuration (part 2)](https://i-blog.csdnimg.cn/blog_migrate/7f7465c62b06b9e992c80a74acbfca58.png)

## VDMA Frame Buffering
The Xilinx VDMA IP implements triple-frame buffering and is configured by C code in Vitis; the VDMA instantiation and C configuration code are shown below:

![VDMA instantiation and C configuration code](https://i-blog.csdnimg.cn/blog_migrate/7b790ea9cd9ab3f5aa8614a6a3db144a.png)

## Video Mixer
The Video Mixer IP is described here in detail;

Supports a maximum resolution of 8K, i.e. it can process video up to 8K;

Supports up to 16 layers of video stitching/overlay, i.e. up to 16 video channels;

Input video format: AXI4-Stream;

Output video format: AXI4-Stream;

SDK software configuration is required -- essentially register configuration over AXI Lite;

A dedicated configuration API is provided; the IP is easy to use by calling these library functions -- refer to the SDK code for details;

Lower FPGA logic resource utilization: compared with a self-written HLS video stitcher, the official Video Mixer uses roughly 30% fewer resources and is more efficient:

Taking the 2-channel video stitching of Project 3 as an example, the Video Mixer logic resource utilization is shown below; please assess your FPGA resources carefully;

![Video Mixer logic resource utilization](https://i-blog.csdnimg.cn/blog_migrate/875010d3d8aac229a9bdb3ad44d13530.png)

## AXI4-Stream to Video Out
The Xilinx Video Timing Controller and AXI4-Stream to Video Out IPs then convert the video stream from AXI4-Stream to VGA timing;

The Video Timing Controller is configured for 1920x1080@60Hz, with the scaled video overlaid on a 1920x1080 black background;

Neither IP requires software configuration; the Video Timing Controller and AXI4-Stream to Video Out instantiations are shown below:

![Video Timing Controller and AXI4-Stream to Video Out instantiation](https://i-blog.csdnimg.cn/blog_migrate/093874d00453f63849eca16d047e3657.png)

## HDMI Output
Finally, a pure-Verilog HDMI TX module drives the video to a monitor; the maximum output resolution of this IP is 1920x1080@60Hz;

The IP instantiation is shown below:

![HDMI TX IP instantiation](https://i-blog.csdnimg.cn/blog_migrate/5360f52293e5197590656ec969a9274b.png)

## Project Source Architecture
The project consists of a Vivado block design and SDK software;

The Vivado block design covers the logic for MIPI decoding, ISP processing, frame buffering and video output;

The SDK software initializes and configures the IP cores used in the block design;

The Vivado block design is shown below:

![Vivado block design](https://i-blog.csdnimg.cn/blog_migrate/d24bb54f0b2cb3a9850582636dad2564.png)

The post-synthesis project hierarchy is shown below:

![Post-synthesis project hierarchy with architecture annotations](./figures/fig23_hierarchy_EN.png)

The Vitis SDK C software configures the IP cores instantiated in the FPGA; open it in Vitis to inspect the source, shown below:

![Vitis SDK C software source with driver annotations](./figures/fig24_sdk_EN.png)

Because the project uses HLS-generated IP cores -- Sensor Demosaic and Gamma LUT -- synthesis/compilation may fail, or warnings may be followed by a missing device ID in Vitis SDK. In that case, change the system time of the PC or apply the official patch; see this author's post for the detailed procedure:

[Go to the post](https://blog.csdn.net/qq_45862617/article/details/122854613?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169988671016800215086158%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169988671016800215086158&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-122854613-null-null.142%5Ev96%5Epc_search_result_base9&utm_term=hls%E7%BB%BC%E5%90%88%E5%A4%B1%E8%B4%A5&spm=1018.2226.3001.4187)

# 5. Vivado Project 1 -- 2-Channel Video Stitching
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with two stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: Video Processing Subsystem IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 2-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below:

![Project 1 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/5e4f64a94f0b2c389f34581e948575ae.png)

# 6. Vivado Project 2 -- 4-Channel Video Stitching
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with four stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: Video Processing Subsystem IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 4-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below:

![Project 2 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/0ee2980f573fd76a0ee67051b645bd64.png)

# 7. Vivado Project 3 -- 2-Channel Video Stitching
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with two stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: Video Processing Subsystem IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 2-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below:

![Project 3 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/dccff8e1d1c0b90f69b5887f10b78f02.png)

# 8. Vivado Project 4 -- 4-Channel Video Stitching
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2022.2;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with four stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution;

MIPI CSI-2 RX solution: Xilinx Vivado MIPI CSI-2 RX Subsystem IP core;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: Video Processing Subsystem IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 4-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below:

![Project 4 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/d807e3e7c15ee2f807ac28888468ab21.png)

# 9. Vivado Project 5 -- 2-Channel Video Stitching
FPGA part on the development board: Xilinx--Artix7--xc7a100tfgg484-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with two stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as custom IP cores;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: self-developed HLS-based solution, packaged as a custom IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 2-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below

![Project 5 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/8a50901629c68994f946a535cdd4bc37.png)

# 10. Vivado Project 6 -- 2-Channel Video Stitching
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with two stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as custom IP cores;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: self-developed HLS-based solution, packaged as a custom IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 2-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below

![Project 6 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/10df691a2d8ae8307ce2351b80c5bc89.png)

# 11. Vivado Project 7 -- 4-Channel Video Stitching
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with four stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as custom IP cores;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: self-developed HLS-based solution, packaged as a custom IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 4-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below

![Project 7 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/eb71de9b466110767e47b30490e5b153.png)

# 12. Vivado Project 8 -- 2-Channel Video Stitching
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with two stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as custom IP cores;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: self-developed HLS-based solution, packaged as a custom IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 2-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below

![Project 8 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/817dcbc38c0b0ede6e293ea3ccc3705a.png)

# 13. Vivado Project 9 -- 4-Channel Video Stitching
FPGA part on the development board: Xilinx--Zynq7020--xc7z020clg400-2;

Development environment: Vivado 2019.1;

Input: OV5640 camera -- MIPI -- 2 lanes -- RAW10 -- 1280x720@60Hz;

Output: HDMI, 1920x1080@60Hz with four stitched video streams overlaid;

MIPI D-PHY solution: hardware all-resistor-network solution with VHDL-based parsing;

MIPI CSI-2 RX solution: pure-VHDL implementation, packaged as custom IP cores;

ISP image processing: Bayer-to-RGB conversion, gamma correction, image scaling, multi-channel video stitching;

Image scaling solution: self-developed HLS-based solution, packaged as a custom IP core, 1280x720 scaled to 960x540;

Video stitching solution: Video Mixer, 4-channel video stitching;

Application: multi-channel MIPI video stitching on Xilinx FPGAs;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3;

Resource utilization and power consumption are shown below

![Project 9 resource utilization and power](https://i-blog.csdnimg.cn/blog_migrate/d25b2c8b901ade06b6a19543b870c729.png)

# 14. Project Porting Notes
## Handling Vivado Version Mismatches
1: If your Vivado version matches the version used for this project, simply open the project;

2: If your Vivado version is older, open the project and choose File -> Save As. This is not entirely reliable, however; the safest approach is to upgrade Vivado to the version used here or newer;

![Vivado: File -> Save As](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3: If your Vivado version is newer, proceed as follows:

![Opening a project created with an older Vivado version](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

After opening the project you will find that all IP cores are locked, as shown below:

![Locked IP cores after opening](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

The IP cores must then be upgraded, as follows:

![IP upgrade (step 1)](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![IP upgrade (step 2)](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## Handling FPGA Part Mismatches
If your FPGA part differs from mine, change the target part as follows:

![Changing the FPGA part (step 1)](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![Changing the FPGA part (step 2)](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![Changing the FPGA part (step 3)](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

After changing the FPGA part, the IP cores must also be upgraded using the procedure described above;

## Additional Notes
1: Since DDR memory is not identical on every board, the MIG IP must be configured according to your own schematic. You may even delete the MIG from the original project, add a fresh IP and reconfigure it from scratch;

2: Modify the pin constraints according to your own schematic, by editing the XDC file;

3: Porting a pure-FPGA design to Zynq requires adding the Zynq processing system (PS) to the project;

# 15. Hardware Bring-up and Verification
## Required Equipment
The following equipment is required:

An FPGA development board, either your own or the same model used here for convenience;

An MIPI OV5640 camera, either your own or the same module used here for convenience;

An HDMI monitor;

The MIPI OV5640 camera is connected to the development board as shown below:

![Connecting the MIPI OV5640 camera to the development board](https://i-blog.csdnimg.cn/blog_migrate/4ca696ae1734dd7633e09b4156042c29.jpeg#pic_center)

Then power up the board, download the bitstream and run the test;

## Hardware Debug -- Video Demo
The 2-channel scaled and stitched video output is shown below:

[Watch the video](https://live.csdn.net/v/embed/393056)

The 4-channel scaled and stitched video output is shown below:

[Watch the video](https://live.csdn.net/v/embed/393057)

# 16. Obtaining the Project Source
The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

The first four projects use the MIPI CSI-2 RX Subsystem IP core for MIPI video decoding; package contents:

![Baidu Netdisk package contents: first four projects](./figures/fig43_netdisk_EN.png)

The remaining five projects use pure VHDL code for MIPI video decoding; package contents:

![Baidu Netdisk package contents: remaining five projects](./figures/fig44_sources_EN.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=801270070422)

# Related Links
Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

