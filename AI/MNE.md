# 目录  
1.MNE中数据结构Raw及其用法简介  
2.MNE中数据结构Epoch及其创建方法  
A.附录  

# 1.MNE中数据结构Raw及其用法简介  
**目录:**  
1.1 Raw数据结构  
1.2 可视化各种信息  
1.3 MNE从头创建Raw对象  

## 1.1 Raw数据结构  
1.概述  
Raw对象主要用来存储连续型数据,核心数据为n_channels和times,也包含Info对象  

2.查看Raw结构  
```python
# 引入python库
import mne
from mne.datasets import sample
import matplotlib.pyplot as plt

# sample的存放地址
data_path = sample.data_path()
# 该fif文件存放地址
fname = str(data_path) + '/MEG/sample/sample_audvis_raw.fif'

"""
如果上述给定的地址中存在该文件，则直接加载本地文件，
如果不存在则在网上下载改数据
"""
raw = mne.io.read_raw_fif(fname)
# 输出结果为  
# Opening raw data file /home/lorianjay/mne_data/MNE-sample-data/MEG/sample/sample_audvis_raw.fif...
#     Read a total of 3 projection items:
#         PCA-v1 (1 x 102)  idle
#         PCA-v2 (1 x 102)  idle
#         PCA-v3 (1 x 102)  idle
#     Range : 25800 ... 192599 =     42.956 ...   320.670 secs
# Ready.
```
打印raw,执行`print(raw)`的输出为`<Raw  |  sample_audvis_raw.fif, n_channels x n_times : 376 x 166800 (277.7 sec), ~3.6 MB, data not loaded>`可以看出核心数据为n_channels和n_times  

3.raw\.info  
打印raw.info得到的信息如下,其中info记录了raw中,有哪些是不良通道(bads)、通道名称ch_names、采样频率sfreq等等  
```console
<Info | 21 non-empty values
 acq_pars: ACQch001 110113 ACQch002 110112 ACQch003 110111 ACQch004 110122 ...
 bads: 2 items (MEG 2443, EEG 053)
 ch_names: MEG 0113, MEG 0112, MEG 0111, MEG 0122, MEG 0123, MEG 0121, MEG ...
 chs: 204 Gradiometers, 102 Magnetometers, 9 Stimulus, 60 EEG, 1 EOG
 custom_ref_applied: False
 description: acquisition (megacq) VectorView system at NMR-MGH
 dev_head_t: MEG device -> head transform
 dig: 146 items (3 Cardinal, 4 HPI, 61 EEG, 78 Extra)
 events: 1 item (list)
 experimenter: MEG
 file_id: 4 items (dict)
 highpass: 0.1 Hz
 hpi_meas: 1 item (list)
 hpi_results: 1 item (list)
 lowpass: 172.2 Hz
 meas_date: 2002-12-03 19:01:10 UTC
 meas_id: 4 items (dict)
 nchan: 376
 proj_id: 1
 proj_name: test
 projs: PCA-v1: off, PCA-v2: off, PCA-v3: off
 sfreq: 600.6 Hz
>
```

4.raw数据访问方式  
通常raw的数据访问方式为`data, times = raw[picks, time_slice]`其中picks是根据条件挑选出来的索引,可以是列表数组或切片;time_slice是时间片  
想要获取raw中所有数据,可以使用`data,times=raw[:]`或`data,times=raw[:,:]`,其中`=raw[:]`里的`:`表示所有通道和所有时间点,`raw[:, :]`更明确,第一个`:`是通道维全选,第二个`:`是时间维全选  
*提示:这里的Raw类,重写了`__getitem__`方法,所以可以像上面这样来访问*  

5.获取良好数据的案例  
```python
import mne
from mne.datasets import sample
import matplotlib.pyplot as plt

data_path = sample.data_path()
fname = str(data_path) + '/MEG/sample/sample_audvis_raw.fif'
raw = mne.io.read_raw_fif(fname)
print(raw.info)

"""
获取10-20秒内的良好的MEG数据结果为channels所对应的的索引
"""
# 根据type来选择 那些良好的MEG信号(良好的MEG信号，通过设置exclude="bads") channel
picks = mne.pick_types(raw.info, meg=True, exclude='bads')
# 指定时间片为10-20秒,最终返回索引6006到12011的采样点,因为上面提到过采样率 sfreq: 600.6 Hz
t_idx = raw.time_as_index([10., 20.])
# 这里的第二个参数t_idx[0]:t_idx[1],返回的是slice(t_idx[0],t_idx[1],None)
data, times = raw[picks, t_idx[0]:t_idx[1]]
# data.T的意思是data的转置
plt.plot(times,data.T)
plt.title("Sample channels")
plt.show()
```
![获取良好数据](resources/MNE/001.png)  


6.按通道维度和时间获取数据  
下面这个例子和上面的例子差不多,将下半部分的代码替换为下述代码  
```python
"""
sfreq:采样频率
raw返回所选信道以及时间段内的数据和时间点(通道维度+时间),分别赋值给data以及times(即raw对象返回的是两个array)
"""
sfreq=raw.info['sfreq']
# 通道维取前5个通道,时间维度取第1秒到第3秒的采样点
data,times=raw[:5,int(sfreq*1):int(sfreq*3)]
plt.plot(times,data.T)
plt.title("Sample channels")
plt.show()
```
![通道维度](resources/MNE/002.png)

6.1 通道维度  
在MNE这类脑电/神经生理数据里,通道(channel)就是<font color="#00FF00">一个传感器或电极记录到的一路信号</font>,`sample_audvis_raw.fif`是一份MNE数据,里面有很多通道,比如若干MEG通道(磁强计、梯度计)、若干EEG通道(头皮电极)、EOG通道(眼电)、ECG通道(心电),`raw[:5]`里的`:5`表示<font color="#00FF00">按通道列表的顺序取前5个通道</font>简单来说<font color="#FF00FF">通道=一路独立的记录信号</font>  

## 1.2 可视化各种信息  
1.绘制各通道的功率谱密度  
```python
# 绘制各通道的功率谱密度
raw.plot_psd()
plt.show()
```
![绘制功率](resources/MNE/003.png)  

2.绘制SSP矢量图  
```python
# 绘制SSP矢量图
raw.plot_projs_topomap()
plt.show()
```
![绘制SPP矢量图](resources/MNE/004.png)  

3.绘制通道频谱图作为topography  
```python
# 绘制通道频谱图作为topography
raw.plot_psd_topo()
plt.show()
```
![绘制通道频谱图作为topography](resources/MNE/005.png)  

4.绘制电极位置  
```python
# 绘制电极位置
raw.plot_sensors()
plt.show()
```
![绘制电极位置](resources/MNE/006.png)  

## 1.3 MNE手动创建Raw对象  
**目录:**  
1.3.1 创建Raw对象概述  
1.3.2 案例1  
1.3.3 案例2  


### 1.3.1 创建Raw对象概述
1.概述  
在实际过程中,有时候需要手动构建数据来创建Raw对象,通过`mne.io.RawArray`类来手动创建Raw对象,创建该对象时其构造函数只接受矩阵和info对象  

2.数据对应的单位  
V:eeg,eog,seeg,emg,ecg,bio,ecog
T:mag
T/m:grad
M:hbo,hbr
Am:dipole
AU:misc
构建一个Raw对象时,需要准备两种数据,一种是data数据,一种是Info数据,data数据是一个二维数据,形状为(n_channels,n_times)  

### 1.3.2 案例1  
1.相关代码  
```python
import mne
import numpy as np
import matplotlib.pyplot as plt

# 生成一个大小为5x1000的二维随机数据,其中5代表5个通道，1000代表times
data = np.random.randn(5, 1000)

# 创建info结构,内容包括:通道名称和通道类型(一共5个通道),设置采样频率为:sfreq=100
info = mne.create_info(
    ch_names=['MEG1', 'MEG2', 'EEG1', 'EEG2', 'EOG'],
    ch_types=['grad', 'grad', 'eeg', 'eeg', 'eog'],
    sfreq=100
)
# 利用mne.io.RawArray类创建Raw对象
custom_raw = mne.io.RawArray(data, info)
print(custom_raw)
输出结果为
"""
Creating RawArray with float64 data, n_channels=5, n_times=1000
    Range : 0 ... 999 =      0.000 ...     9.990 secs
Ready.
<RawArray | 5 x 1000 (10.0 s), ~47 KiB, data loaded>
"""
```
*提示:data和info的通道是需要对应的,都是5个*  

2.对图像进行缩放  
在上述代码后附加如下代码  
```python
"""
对图形进行缩放
对于实际的EEG / MEG数据，应使用不同的比例因子。
对通道eeg、grad，eog的数据进行2倍缩放
"""
scalings = {'eeg': 2, 'grad': 2,'eog':2}
custom_raw.plot(n_channels=5, 
                scalings=scalings,
                title='Data from arrays',
         show=True, block=True)

plt.show()
```
![缩放](resources/MNE/007.png)  

### 1.3.3 案例2  
1.引入依赖  
```python
import numpy as np
import neo

import mne
import matplotlib.pyplot as plt
```

2.创建数据  
构建正余弦数据模拟mag,grad信号其中采样频率为1000Hz,时间为0到10s  
```python
# 创建任意数据
sfreq = 1000  # 采样频率
times = np.arange(0, 10, 0.001)  # Use 10000 samples (10s)

sin = np.sin(times * 10)  # 乘以 10 缩短周期
cos = np.cos(times * 10)
sinX2 = sin * 2
cosX2 = cos * 2

# 数组大小为 4 X 10000.
data = np.array([sin, cos, sinX2, cosX2])

# 定义 channel types and names.
ch_types = ['mag', 'mag', 'grad', 'grad']
ch_names = ['sin', 'cos', 'sinX2', 'cosX2']
```

3.创建info对象  
```python
# 创建info对象
info = mne.create_info(ch_names=ch_names,
                       sfreq=sfreq, 
                       ch_types=ch_types)
```

4.利用RawArray创建raw对象  
```python
# 利用mne.io.RawArray创建raw对象
raw = mne.io.RawArray(data, info)
"""
对图形进行缩放
对于实际的EEG / MEG数据，应使用不同的比例因子。
对通道mag的数据进行2倍缩小，对grad的数据进行1.7倍缩小
"""
scalings = {'mag': 2, 'grad':1.7}

raw.plot(n_channels=4, scalings=scalings, title='Data from arrays',
         show=True, block=True)
# 可以采用自动缩放比例,只要设置scalings='auto'即可
scalings = 'auto'
raw.plot(n_channels=4, scalings=scalings,
         title='Auto-scaled Data from arrays',
         show=True, block=True)
plt.show()
```

5.最终结果  
![案例](resources/MNE/009.png)  
![案例](resources/MNE/008.png)  

# 2.MNE中数据结构Epoch及其创建方法  
**目录:**  
2.1 Epoch概念简介  
2.2 读取fif文件创建Epoch对象  
2.3 手动创建Epoch对象  


## 2.1 Epoch概念简介  
*提示:epoch概念在[[DeepLearing#354-基于测试数据的评价]]中详细解释过,但是在EG中稍微有些不同*  
1.概述  
<font color="#00FF00">从连续的脑电图信号中提取一些特定时间窗口的信息,这些时间窗口可以称作epochs</font>,由于EEG是连续手机的,要分析脑电事件相关的电位时,需要将信号<font color="#FFC800">切分</font>成时间片段,这些时间片段杀被锁定到某个具体事件中的时间片段  
比如在EEGLAB分析中,EEGLAB将连续数据视为由一个较长的时期(long epoch)组成,而将数据切分后,它由多个较小的时期(small epoch)组成  

2.例子  
假设有一个长度为60s的信号X,采样频率为1HZ,脑电信号的矩阵表示为1x60的矩阵,如果将信号划分成一些2s的信号,则将有30个epoch(也就是说,每2s对应一个epoch信号)
在MNE中,<font color="#FF00FF">Epoch对象是一种把连续型数据作为时间段集合的表示方法</font>,形状为`(n_events,n_channels,n_times)`的数组形式  

3.创建Epochs对象的方式  
一共有三种分别是:通过Raw对象和事件事件点(event times)、通过读取.fif文件数据生成Epoch对象、通过mne.EpochsArray手动创建Epoch对象  
*补充:这里主要介绍后两种的创建方法*  

## 2.2 读取fif文件创建Epoch对象  
1.步骤  
(1)读取fif文件,构建raw对象->(2)创建event对象->(3)创建epoch对象->(4)对epoch进行叠加平均得到evoked对象->(5)绘制evoked  

2.实现代码  
```python
import mne
from mne import io
from mne.datasets import sample

data_path = str(sample.data_path())

raw_fname = data_path + '/MEG/sample/sample_audvis_filt-0-40_raw.fif'
event_fname = data_path + '/MEG/sample/sample_audvis_filt-0-40_raw-eve.fif'
event_id, tmin, tmax = 1, -0.2, 0.5
# 读取fif文件,创建raw对象
raw = io.read_raw_fif(raw_fname)
# 读取包含event的fif文件，创建event对象
events = mne.read_events(event_fname)

# 挑选通道:EEG + MEG - bad channels 
raw.info['bads'] += ['MEG 2443', 'EEG 053']  # bads + 2 more
picks = mne.pick_types(raw.info, meg=True, eeg=False, stim=True, eog=True,
                       exclude='bads')
# 读取Epoch数据
epochs = mne.Epochs(raw, events, event_id, tmin, tmax, proj=True,
                    picks=picks, baseline=(None, 0), preload=True,
                    reject=dict(grad=4000e-13, mag=4e-12, eog=150e-6))
# 对epochs数据进行求平均获取诱发响应
evoked = epochs.average()
evoked.plot(time_unit='s')
```

3.结果  
![读取fit文件](resources/MNE/010.png)  

## 2.3 手动创建Epoch对象  
**目录:**  
2.3.1 概述  
2.3.2 案例1  
2.3.3 案例2  

### 2.3.1 概述  
1.概述  
在实际过程中,有时候需要手动构建数据来创建epochs对象  
方式为,利用mne.EpochsArray创建Epochs对象,创建时直接构建numpy数组即可,数组的形状必须是`(n_epochs, n_chans, n_times)`  

2.数据对应的单位  
V:eeg,eog,seeg,emg,ecg,bio,ecog
T:mag
T/m:grad
M:hbo,hbr
Am:dipole
AU:misc

### 2.3.2 案例1  
1.引入依赖  
```python
import mne
import numpy as np
import matplotlib.pyplot as plt
```

2.构建数据  
构建一个大小为10x5x200的三维数组,数组中数据是随机数,第一维数据表示:10epochs、第二维数据表示:5channels、第三维数据表示:2 seconds per epoch;正好对应`(n_epochs, n_chans, n_times)`  
```python
# 采样频率
sfreq = 100
data = np.random.randn(10, 5, sfreq * 2)

# 创建一个info结构
info = mne.create_info(
    ch_names=['MEG1', 'MEG2', 'EEG1', 'EEG2', 'EOG'],
    ch_types=['grad', 'grad', 'eeg', 'eeg', 'eog'],
    sfreq=sfreq
)
```























# A.附录  
*提示:本教材来源于[脑机接口社区](https://mp.weixin.qq.com/s/KmUlAsyUVJ3_2OuxLdBMCA)*  
