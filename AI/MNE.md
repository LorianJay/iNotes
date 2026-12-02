# 目录  
1.MNE中数据结构Raw及其用法简介  
2.MNE中数据结构Epoch及其创建方法  
3.MNE中数据结构Evoked及其对象创建  
4.Python机器学习算法随机森林判断睡眠类型  
5.Python读取.set文件和.locs文件  
6.Python读取.edf文件  
7.参考电极简介  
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
如果上述给定的地址中存在该文件,则直接加载本地文件,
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
# 根据type来选择 那些良好的MEG信号(良好的MEG信号,通过设置exclude="bads") channel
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

# 生成一个大小为5x1000的二维随机数据,其中5代表5个通道,1000代表times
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
对于实际的EEG / MEG数据,应使用不同的比例因子.
对通道eeg、grad,eog的数据进行2倍缩放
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
对于实际的EEG / MEG数据,应使用不同的比例因子.
对通道mag的数据进行2倍缩小,对grad的数据进行1.7倍缩小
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
*提示:epoch概念在[[DeepLearing#354-基于测试数据的评价]]中详细解释过,但是在EEG中稍微有些不同*  
1.概述  
<font color="#00FF00">从连续的脑电图信号中提取一些特定时间窗口的信息,这些时间窗口可以称作epochs</font>,由于EEG是连续收集的,要分析脑电事件相关的电位时,需要将信号<font color="#FFC800">切分</font>成时间片段,这些时间片段被锁定到某个具体事件中的时间片段  
比如在EEGLAB分析中,EEGLAB将连续数据视为由一个较长的时期(long epoch)组成,而将数据切分后,它由多个较小的时期(small epoch)组成  

2.例子  
假设有一个长度为60s的信号X,采样频率为1HZ,脑电信号的矩阵表示为1x60的矩阵,如果将信号划分成一些2s的信号,则将有30个epoch(也就是说,每2s对应一个epoch信号)
在MNE中,<font color="#FF00FF">Epoch对象是一种把连续型数据作为时间段集合的表示方法对象</font>,形状为`(n_events,n_channels,n_times)`的数组形式,它就相当于一个三维矩阵  
X轴(n_events)为试次(trail),假设这里有100次试次
Y轴(n_channels)为通道,比如3个电极,C3、Cz、C4
Z轴(n_times)为时间,比如2秒,以250HZ为采样率就是500个点  
比如切出100个干净的试次,那么整体形状就是(100, 3, 500)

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
# 读取包含event的fif文件,创建event对象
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

3.构建events  
在创建Epochs对象时,必须提供一个events数组,事件(event)描述的是某一种波形(症状)的起始点,其为一个三元组,形状为(n_events,3)  
第一列元素以整数来描述的事件起始采样点  
第二列元素对应的是当前事件来源的刺激通道(stimulus channel)的先前值(previous value),该值大多数情况是0  
第三列元素表示的是该event的id  
```python
events = np.array([
    [0, 0, 1],
    [1, 0, 2],
    [2, 0, 1],
    [3, 0, 2],
    [4, 0, 1],
    [5, 0, 2],
    [6, 0, 1],
    [7, 0, 2],
    [8, 0, 1],
    [9, 0, 2],
])
```

3.1 设置事件的ID  
如果是dict(字典),则以后可以使用这些键访问关联的事件,示例:dict(听觉=1,视觉=3)
如果是int,将创建一个id为string的dict
如果是列表,则使用列表中指定ID的所有事件
如果没有,则所有事件都将与一起使用,并使用与事件id整数对应的字符串整数名称创建dict
```python
# 创建event id,受试者或者微笑或者皱眉
event_id = dict(smiling=1, frowning=2)
# tmin:event开始前的时间,如果未指定,则默认为0
# 设置事件开始前时间为-0.1s
tmin = -0.1
```

4.创建epochs对象  
```python
# 利用mne.EpochsArray创建epochs对象
custom_epochs = mne.EpochsArray(data, info, events, tmin, event_id)
print(custom_epochs)
# 绘制
_ = custom_epochs['smiling'].average().plot(time_unit='s')
```

5.最终结果  
![手动创建epoch](resources/MNE/011.png)  

### 2.3.3 案例2  
1.代码  
```python
import numpy as np
import neo

import mne
import matplotlib.pyplot as plt

# 设置event id,用来识别events.
event_id = 1
# 第一列表示样本编号
events = np.array([[200, 0, event_id],
                   [1200, 0, event_id],
                   [2000, 0, event_id]])  # List of three arbitrary events

sfreq = 1000  # 采样频率
times = np.arange(0, 10, 0.001)  # Use 10000 samples (10s)

sin = np.sin(times * 10)  # 乘以 10 缩短周期
cos = np.cos(times * 10)

"""
利用sin和cos创建一个2个通道的700 ms epochs的数据集
只要是(n_epochs, n_channels, n_times)形状的数据,都可以被用来创建
"""
epochs_data = np.array([[sin[:700], cos[:700]],
                        [sin[1000:1700], cos[1000:1700]],
                        [sin[1800:2500], cos[1800:2500]]])

ch_names = ['sin', 'cos']
ch_types = ['mag', 'mag']
info = mne.create_info(ch_names=ch_names, sfreq=sfreq, ch_types=ch_types)

epochs = mne.EpochsArray(epochs_data, info=info, events=events,
                         event_id={'arbitrary': 1})

epochs.plot(scalings='auto' )
plt.show()
```

2.结果  
![手动创建epoch](resources/MNE/012.png)  

# 3.MNE中数据结构Evoked及其对象创建  
**目录:**  
3.1 Evoked结构  
3.2 Evoked结构简介  
3.3 读取evoked文件创建evoked对象  
3.4 MNE手动创建Evoked对象  


## 3.1 Evoked结构  
1.概述  
Evoked potential(EP)诱发电位(或诱发反应)是指在<font color="#00FF00">出现诸如闪光或纯音之类的刺激后,从人类或其他动物的神经系统,特别是大脑的特定部分记录的特定模式的电位</font>,不同形式和类型的刺激会产生不同类型的电位  
诱发电位振幅往往较低,从小于1微伏到数微伏不等,而脑电图为数十微伏,肌电图为毫伏,心电图通常接近20毫伏,为了在EEG、ECG、EMG等生物信号和环境噪声的背景下解决这些低幅度电位,通常需要对信号进行平均,信号被时间锁定在刺激上,大部分噪声是随机产生的,这样就可以通过对重复响应来平均掉噪声  
诱发电位(Evoked)结构主要用于存储实验期间的平均数据,在MNE中,创建Evoked对象通常使用mne.Epochs.average()来平均epochs数据来实现  

## 3.2 Evoked结构简介  
1.引入依赖  
```python
import os.path as op
import matplotlib.pyplot as plt
import mne
```

2.从fif文件中读取诱发数据  
```python
# 从文件中读取诱发数据集
data_path = mne.datasets.sample.data_path()
fname = op.join(data_path, 'MEG', 'sample', 'sample_audvis-ave.fif')
evokeds = mne.read_evokeds(fname, baseline=(None, 0), proj=True)
print(evokeds)

"""
输出结果为  
Applying baseline correction (mode: mean)
    Read a total of 4 projection items:
        PCA-v1 (1 x 102) active
        PCA-v2 (1 x 102) active
        PCA-v3 (1 x 102) active
        Average EEG reference (1 x 60) active
    Found the data of interest:
        t =    -199.80 ...     499.49 ms (Right visual)
        0 CTF compensation matrices available
        nave = 58 - aspect type = 100
Projections have already been applied. Setting proj attribute to True.
Applying baseline correction (mode: mean)
"""
```

3.condition参数  
使用read_evokeds函数加载诱发文件,并返回evoked实例列表,可以使用condition参数来读取指定类别  
其中类别有`['Left Auditory', 'Right Auditory', 'Left Visual', 'Right Visual']`等类别  
```python
# 把上面的read_evokeds代码换成下面的
evoked = mne.read_evokeds(fname, condition='Left Auditory')
evoked.apply_baseline((None, 0)).apply_proj()
print(evoked)
"""
输出结果为  
    Read a total of 4 projection items:
        PCA-v1 (1 x 102) active
        PCA-v2 (1 x 102) active
        PCA-v3 (1 x 102) active
        Average EEG reference (1 x 60) active
    Found the data of interest:
        t =    -199.80 ...     499.49 ms (Left Auditory)
        0 CTF compensation matrices available
        nave = 55 - aspect type = 100
Projections have already been applied. Setting proj attribute to True.
No baseline correction applied
Applying baseline correction (mode: mean)
Projections have already been applied. Setting proj attribute to True.
<Evoked | 'Left Auditory' (average, N=55), -0.1998 – 0.49949 s, baseline -0.199795 – 0 s, 376 ch, ~4.4 MiB>
"""
```

4.打印evoked的信息  
```python
# 打印evoked的信息,这个信息和Raw对象以及Epochs对象中的info很相似
print(evoked.info)
print(evoked.times)

# 查看evoked结构其他属性  
print(evoked.nave)  # Number of averaged epochs.
print(evoked.first)  # First time sample.
print(evoked.last)  # Last time sample.
print(evoked.comment)  # Comment on dataset. Usually the condition.
print(evoked.kind)  # Type of data, either average or standard_error.
"""
输出结果如下
55
-120
300
Left Auditory
average
"""
```

5.全局能量谱  
快速提取并绘制全局能量谱(Global Field Power,GFP)作为跨通道的标准偏差,这里仅对EEG显示  
```python
gfp = evoked.copy().pick_types(eeg=True, meg=False).data.std(axis=0)
fig, ax = plt.subplots(1)
ax.plot(evoked.times, gfp / 1e6)  # scale to uV
ax.set(xlabel='Time (sec)', ylabel='GFP (uV)')
fig.tight_layout()
plt.show()
```
![全局能量谱](resources/MNE/013.png)  

## 3.3 读取evoked文件创建evoked对象  
*提示:sample_audvis-ave.fif文件包含了听觉<font color="#FFC800">诱发电位</font>*  
1.读取fif文件,创建evoked对象  
```python
from mne import read_evokeds
from mne.datasets import sample
import matplotlib.pyplot as plt

# 文件存放地址
data_path = str(sample.data_path())
fname = data_path + '/MEG/sample/sample_audvis-ave.fif'

# 读取fif文件:sample_audvis-ave.fif只读取左听觉的电位数据
condition = 'Left Auditory'
evoked = read_evokeds(fname, condition=condition, baseline=(None, 0),
                      proj=True)
```

2.绘制evoked数据  
将结果显示为<font color="#00FF00">蝶形图</font>,可以通过使用exclude=[],这里不排除不良通道,将不良通道以红色显示  
![evoke数据](resources/MNE/014.png)  

3.二维显示  
将结果以二维图片的形式显示(x:time,y:channels,color:amplitude),将刚才2处的代码替换为下面的内容  
```python
evoked.plot_image(exclude=[], time_unit='s')
plt.show()
```

## 3.4 MNE手动创建Evoked对象
**目录:**  
3.4.1 概述  
3.4.2 案例1  
3.4.3 案例2  

### 3.4.1 概述  
1.概述  
在实际过程中,有时需要从头自动构建数据来创建Evoked对象,
方式为,利用mne.EvokedArray创建Evoked对象,创建时直接构建numpy数组即可,数组的形状必须是`(n_epochs, n_chans, n_times)`  

2.数据对应的单位  
V:eeg,eog,seeg,emg,ecg,bio,ecog
T:mag
T/m:grad
M:hbo,hbr
Am:dipole
AU:misc

### 3.4.2 案例1  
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

3.创建evoked对象  
利用mne.EvokedArray创建Evoked对象  
```python
# tmin:event开始前的时间,如果未指定,则默认为0
# 设置事件开始前时间为-0.1s
tmin = -0.1
# 对数据求平均
data_evoked = data.mean(0)
# epochs的数量
nave = data.shape[0]
# 给evoked起一个名称
comment = "Smiley faces"
# 利用mne.EvokedArray创建Evoked对象
evoked_array = mne.EvokedArray(data_evoked, info, tmin,
                               comment=comment, nave=nave)
print(evoked_array)
_ = evoked_array.plot(time_unit='s')
```

4.运行结果  
![Evoke](resources/MNE/015.png)  

### 3.4.3 案例2  
1.代码  
```python
import numpy as np
import neo

import mne
import matplotlib.pyplot as plt

# 设置event id,用来识别events.
event_id = 1
# 第一列表示样本编号
events = np.array([[200, 0, event_id],
                   [1200, 0, event_id],
                   [2000, 0, event_id]])  # List of three arbitrary events

sfreq = 1000  # 采样频率
times = np.arange(0, 10, 0.001)  # Use 10000 samples (10s)

sin = np.sin(times * 10)  # 乘以 10 缩短周期
cos = np.cos(times * 10)

"""
利用sin和cos创建一个2个通道的700 ms epochs的数据集
只要是(n_epochs, n_channels, n_times)形状的数据,都可以被用来创建
"""
epochs_data = np.array([[sin[:700], cos[:700]],
                        [sin[1000:1700], cos[1000:1700]],
                        [sin[1800:2500], cos[1800:2500]]])

ch_names = ['sin', 'cos']
ch_types = ['mag', 'mag']
info = mne.create_info(ch_names=ch_names, sfreq=sfreq, ch_types=ch_types)

nave = len(epochs_data)  # Number of averaged epochs
evoked_data = np.mean(epochs_data, axis=0)

evokeds = mne.EvokedArray(evoked_data, info=info, tmin=-0.2,
                          comment='Arbitrary', nave=nave)

picks = mne.pick_types(info, meg=True, eeg=False, misc=False)

evokeds.plot(picks=picks, show=True, units={'mag': '-'},
             titles={'mag': 'sin and cos averaged'}, time_unit='s')
plt.show()
```

2.运行结果  
![手动创建evoke](resources/MNE/016.png)  

# 4.Python机器学习算法随机森林判断睡眠类型  
**目录:**  
4.1 概述  
4.2 实战  

## 4.1 概述  
1.概述  
本章通过对多导睡眠图数据(Polysomnography,PSG)进行睡眠阶段的分类来判断睡眠的类型  
训练阶段使用Alice的睡眠数据进行训练,测试阶段使用训练结果对Bob的睡眠数据进行测试,判断其睡眠类型  

2.多导睡眠图  
<font color="#FFC800">多导睡眠图</font>(Polysomnography,PSG)又称睡眠脑电图,主要用于睡眠和梦境研究以及抑郁症和睡眠呼吸暂停综合征的诊断;多导睡眠图是通过不同部位的生物电或通过不同传感获得生物讯号,经前置放大,输出为不同的电讯号,记录出不同的图形以供分析  

3.数据集介绍  
本案例用的数据是来自于PhysioNet上关于健康受试者的年龄对睡眠影响研究的公开数据集的一个子集mne.datasets.sleep_physionet.age.fetch_data可以下载PhysioNet数据集的子数据集  
该子数据集中包含20位受试者的实验数据,记录当时年龄为25-34岁的10位男性和10位女性的实验数据;由于受试者13的第二个记录遗失了,所以除了受试者13以外,每个受试者都有两次夜间记录  

4.数据集标签  
Sleep Physionet数据集使用8个标签进行标注,代表8个阶段  
Wake (W),Stage 1,Stage 2,Stage 3,Stage 4,REM(R),Movement time(M),Stage(?). Stage(?)-(not scored)  
上述标签的含义分别为:  
唤醒-Wake(W)、第1阶段、第2阶段、第3阶段、第4阶段,对应于从轻度睡眠到深度睡眠的范围  
REM睡眠(R),其中REM是Rapid Eye的缩写,表示快速眼运动睡眠  
运动(M)和阶段(?)的任何未得分部分

## 4.2 实战  
1.引入依赖  
```python
import numpy as np
import matplotlib.pyplot as plt

import mne
from mne.datasets.sleep_physionet.age import fetch_data
from mne.time_frequency import psd_welch

from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score
from sklearn.metrics import confusion_matrix
from sklearn.metrics import classification_report
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import FunctionTransformer
```

2.加载数据  
这里从两个主题下载数据,最终目标是获得时间片段(epoch)以及相关的地面真理,MNE提供了`mne.datasets.sleep_physionet.age.fetch_data()`可以方便地从Sleep Physionet数据集下载数据,给定主题和记录的列表,提取程序将下载数据并为每个主题提供数据  
其中PSG.edf文件数据包含多导睡眠图,来自EEG头盔的原始数据、Hypnogram.edf文件数据包含专家记录的注释  
然后将这两个对象合并到mne.io.Raw对象中,就可以根据注释的描述提取事件以获得时间片段(epochs)  
```python
"""
可以通过
mne.datasets.sleep_physionet.age.fetch_data(subjects,recording,path)
来获取PhysioNet多导睡眠图数据集文件.
subjects:表示想要使用哪些受试者对象,可供选择的受试者对象范围为0-19.
recording:表示夜间记录的编号(索引),有效值为:[1]、[2]或[1、2];因为一共只有两晚
path:PhysioNet数据的存放地址,如果没有给定,则加载默认存放数据的地址；
如果默认存放数据集的地址不存在数据,则从网络中下载相关数据.
"""
# 选择两个受试者实验对象ALICE, BOB(该名字并非实验中的真实名,这里是为了方便才临时取的名字)
ALICE, BOB = 0, 1
# 加载ALICE, BOB的实验数据文件,subjects本质传入的是索引值(对应受试者编号)
[alice_files, bob_files] = fetch_data(subjects=[ALICE, BOB], recording=[1])

# 通道名称映射
mapping = {'EOG horizontal': 'eog',
           'Resp oro-nasal': 'misc',
           'EMG submental': 'misc',
           'Temp rectal': 'misc',
           'Event marker': 'misc'}

#读取ALICE的edf文件,和其对应的注释文件
raw_train = mne.io.read_raw_edf(alice_files[0])
annot_train = mne.read_annotations(alice_files[1])

raw_train.set_annotations(annot_train, emit_warning=False)
raw_train.set_channel_types(mapping)

# 绘制从0s开始,时间窗口长度为40s的连续通道数据波形图
raw_train.plot(duration=40, scalings='auto')
plt.show()
```
绘制结果如下  
![加载数据](resources/MNE/017.png)  

2.1 事件
这里仅使用5个阶段,Wake (W),Stage 1,Stage 2,Stage 3,Stage 4,REM(R),所以这里使用`mne.events_from_annotations()`中的`event_id`参数来选择感兴趣的事件,并将事件标识符与每个事件相关联,在上述代码新增如下内容  
```python
# 睡眠表示与事件映射
annotation_desc_2_event_id = {'Sleep stage W': 1,
                              'Sleep stage 1': 2,
                              'Sleep stage 2': 3,
                              'Sleep stage 3': 4,
                              'Sleep stage 4': 4,
                              'Sleep stage R': 5}

events_train, _ = mne.events_from_annotations(
    raw_train, event_id=annotation_desc_2_event_id, chunk_duration=30.)

# 创建一个新的event_id以统一 阶段3和4
event_id = {'Sleep stage W': 1,
            'Sleep stage 1': 2,
            'Sleep stage 2': 3,
            'Sleep stage 3/4': 4,
            'Sleep stage R': 5}

# 绘制事件数据
mne.viz.plot_events(events_train, event_id=event_id,
                    sfreq=raw_train.info['sfreq'])

# 保留颜色代码以便进一步绘制
stage_colors = plt.rcParams['axes.prop_cycle'].by_key()['color']
```
![睡眠表示与事件映射](resources/MNE/018.png)  

2.2 根据注释中的事件从数据创建epochs(时间片段)  
```python
tmax = 30. - 1. / raw_train.info['sfreq']  # tmax in included
# 所创建的是时间从tmin=0开始,到tmax为止的epochs
epochs_train = mne.Epochs(raw=raw_train, events=events_train,
                          event_id=event_id, tmin=0., tmax=tmax, baseline=None)

print(epochs_train)
"""
输出结果如下
2650 matching events found
No baseline correction applied
0 projection items activated
<Epochs | 2650 events (good & bad), 0 – 29.99 s (baseline off), ~10 KiB, data not loaded,
 'Sleep stage W': 1997
 'Sleep stage 1': 58
 'Sleep stage 2': 250
 'Sleep stage 3/4': 220
 'Sleep stage R': 125>
"""
```

3.加载Bob的数据作为测试数据  
按照上述相同的步骤来获取Bob的测试数据  
```python
raw_test = mne.io.read_raw_edf(bob_files[0])
annot_test = mne.read_annotations(bob_files[1])
raw_test.set_annotations(annot_test, emit_warning=False)
raw_test.set_channel_types(mapping)
events_test, _ = mne.events_from_annotations(
    raw_test, event_id=annotation_desc_2_event_id, chunk_duration=30.)
epochs_test = mne.Epochs(raw=raw_test, events=events_test, event_id=event_id,
                         tmin=0., tmax=tmax, baseline=None)

print(epochs_test)
```

4.特征工程  
观察不同睡眠阶段的功率谱密度(PSD)图,可以看到不同睡眠阶段具有不同的特征,这些签名在Alice和Bob的数据中保持相似  
在本节的其余部分中,将基于特定频带中的相对功率来创建EEG特征,以捕获数据中睡眠阶段之间的差异  
```python
ALICE, BOB = 0, 1
[alice_files, bob_files] = fetch_data(subjects=[ALICE, BOB], recording=[1])
mapping = {'EOG horizontal': 'eog',
           'Resp oro-nasal': 'misc',
           'EMG submental': 'misc',
           'Temp rectal': 'misc',
           'Event marker': 'misc'}
raw_train = mne.io.read_raw_edf(alice_files[0])
annot_train = mne.read_annotations(alice_files[1])

raw_train.set_annotations(annot_train, emit_warning=False)
raw_train.set_channel_types(mapping)
annotation_desc_2_event_id = {'Sleep stage W': 1,
                              'Sleep stage 1': 2,
                              'Sleep stage 2': 3,
                              'Sleep stage 3': 4,
                              'Sleep stage 4': 4,
                              'Sleep stage R': 5}
events_train, _ = mne.events_from_annotations(
    raw_train, event_id=annotation_desc_2_event_id, chunk_duration=30.)
event_id = {'Sleep stage W': 1,
            'Sleep stage 1': 2,
            'Sleep stage 2': 3,
            'Sleep stage 3/4': 4,
            'Sleep stage R': 5}
stage_colors = plt.rcParams['axes.prop_cycle'].by_key()['color']
tmax = 30. - 1. / raw_train.info['sfreq']  # tmax in included
epochs_train = mne.Epochs(raw=raw_train, events=events_train,
                          event_id=event_id, tmin=0., tmax=tmax, baseline=None)
print(epochs_train)
raw_test = mne.io.read_raw_edf(bob_files[0])
annot_test = mne.read_annotations(bob_files[1])
raw_test.set_annotations(annot_test, emit_warning=False)
raw_test.set_channel_types(mapping)
events_test, _ = mne.events_from_annotations(
    raw_test, event_id=annotation_desc_2_event_id, chunk_duration=30.)
epochs_test = mne.Epochs(raw=raw_test, events=events_test, event_id=event_id,
                         tmin=0., tmax=tmax, baseline=None)
print(epochs_test)
# 下面这部分是新增代码
fig, (ax1, ax2) = plt.subplots(ncols=2)

# iterate over the subjects
stages = sorted(event_id.keys())
for ax, title, epochs in zip([ax1, ax2],
                             ['Alice', 'Bob'],
                             [epochs_train, epochs_test]):

    for stage, color in zip(stages, stage_colors):
        epochs[stage].plot_psd(area_mode=None, color=color, ax=ax,
                               fmin=0.1, fmax=20., show=False,
                               average=True, spatial_colors=False)
    ax.set(title=title, xlabel='Frequency (Hz)')
ax2.set(ylabel='uV^2/hz (dB)')
ax2.legend(ax2.lines[2::3], stages)
plt.tight_layout()
plt.show()
```
![特征工程](resources/MNE/019.png)  

5.设计scikit-learn转换器  
创建一个函数,根据特定频带中的相对功率提取脑电图特征,从而能够根据脑电图信号预测睡眠阶段
```python
def eeg_power_band(epochs):
    """脑电相对功率带特征提取
    该函数接受一个mne.Epochs对象,
    并基于与scikit-learn兼容的特定频带中的相对功率创建EEG特征;
    Parameters
    ----------
    epochs : Epochs
        The data.
    Returns
    -------
    X : numpy array of shape [n_samples, 5]
        Transformed data.
    """
    # 特定频带
    FREQ_BANDS = {"delta": [0.5, 4.5],
                  "theta": [4.5, 8.5],
                  "alpha": [8.5, 11.5],
                  "sigma": [11.5, 15.5],
                  "beta": [15.5, 30]}

    spectrum = epochs.compute_psd(method='welch', picks='eeg',
                                  fmin=0.5, fmax=30.)
    psds, freqs = spectrum.get_data(return_freqs=True)
    # 归一化 PSDs
    psds /= np.sum(psds, axis=-1, keepdims=True)

    X = []
    for fmin, fmax in FREQ_BANDS.values():
        psds_band = psds[:, :, (freqs >= fmin) & (freqs < fmax)].mean(axis=-1)
        X.append(psds_band.reshape(len(psds), -1))

    return np.concatenate(X, axis=1)
```

6.根据Alice的数据来预测Bob的睡眠阶段  
使用scikit-learn进行多分类,下面展示了解决如何从Alice的数据中预测Bob的睡眠阶段并尽可能避免重复样板代码的问题,这里将利用sckit-learn的Pipeline和FunctionTransformer,下面的代码最终预测结果为86.1%  
*补充:Pipeline可以将许多算法模型串联起来,可以用于把多个estamitors级联成一个estamitor,比如将特征提取、归一化、分类组织在一起形成一个典型的机器学习问题工作流,FunctionTransformer将python函数转换为与estamitor兼容的对象*  
```python
pipe = make_pipeline(FunctionTransformer(eeg_power_band, validate=False),
                     RandomForestClassifier(n_estimators=100, random_state=42))
# 训练
y_train = epochs_train.events[:, 2]
pipe.fit(epochs_train, y_train) 

# 预测
y_pred = pipe.predict(epochs_test)

# 评估准确率
y_test = epochs_test.events[:, 2]
acc = accuracy_score(y_test, y_pred)

print("Accuracy score: {}".format(acc))
"""
输出的结果为  
0 bad epochs dropped
Effective window size : 20.480 (s)
Accuracy score: 0.8615274803711634
"""
```

7.查看分析报告  
添加代码查看分析报告做进一步分析  
```python
print(classification_report(y_test, y_pred, target_names=event_id.keys()))  
"""
输出结果为  
                 precision    recall  f1-score   support

  Sleep stage W       0.88      1.00      0.94      1856
  Sleep stage 1       0.08      0.04      0.05       109
  Sleep stage 2       0.90      0.77      0.83       562
Sleep stage 3/4       0.80      0.92      0.86       105
  Sleep stage R       0.61      0.18      0.27       170

       accuracy                           0.86      2802
      macro avg       0.65      0.58      0.59      2802
   weighted avg       0.83      0.86      0.84      2802
"""
```
从分类报告中可以看出,Bob的每个阶段训练测试样本,以及对应的睡眠阶段的精度;比如W阶段的精度为86%,测试样本为1856,测试总样本为2802,也可以看到其他一些指标比如召回率和F1值  

# 5.Python读取.set文件和.locs文件  
**目录:**  
5.1 概述  
5.2 .set文件读取  


## 5.1 概述  
1.概述  
本案例主要介绍如何读取eeglab示例文件.set以及.locs文件  
`.set`文件记录的是采集的信息,主要内容包括通道数,事件数,开始时间与结束时间等  
`.locs`文件记录的是电极位置信息  

2.下载EEGLAB  
访问EEGLAB的[官网](https://sccn.ucsd.edu/eeglab/),然后点击左侧的download随便写一点信息下载就可以了,下载后记得解压拷贝数据集路径  

## 5.2 .set文件读取  
1.读取方式  
mne中使用`mne.io.read_raw_eeglab()`读取`.set`文件  

2.read_raw_eeglab函数概述  
```python
mne.io.read_raw_eeglab(input_fname,montage='deprecated',eog=(),preload=False,uint16_codec=None,verbose=None) return RawEEGLAB();
```

3.参数解释
* input_fname:.set文件的存放路径
* montage='deprecated':该参数已经舍弃了,现在它的功能可以通过set_montage方法来实现;  
* eog:指定eog通道的通道名称或索引,如果设置为auto,则使用包含eog和eye的通道名称,默认情况为空元组,`eog=()`表示的默认值为空元组  
* preload:是否预加载,类型str或者bool如果为True,则数据将预加载到内存中,以满足更快速的索引
* uint16_codec:类型str或者None允许指定读取字符数组时应用的编解码器(比如"latin1"或者"utf-8")  

4.案例  

4.1 引入依赖  
```python
import mne
import matplotlib.pyplot as plt
```

4.2 使用mne.io.read_raw_eeglab函数  
利用mne.io.read_raw_eeglab函数来读取.set文件  
```python
# 数据集路径
fname = "/home/lorianjay/root/document/ComputerScience/DataSet/eeglab/sample_data/eeglab_data.set"

# 通过mne.io.read_raw_eeglab来读取.set文件,得到原始数据对象
raw = mne.io.read_raw_eeglab("Eeglab_data.set",preload=False)
```

4.3 绘制从第5s开始,5s时间窗口长的原始数据  
```python
"""
绘制从第5s开始,5s时间窗口长的原始数据

start:指定开始绘制的时间
duration:要绘制的时间窗口(绘制多长时间的数据)

从该图中可以看出每个通道的数据波动情况,可以通过设置duration的大小来放大或缩小

这个有点类似于eeglab中,放大缩小功能
这里相同大小的窗口显示更短时间的数据,相当于eeglab中的选中数据进行放大,反之,即缩小
"""
raw.plot(start=5, duration=5)
plt.show()
```
![set文件读取](resources/MNE/020.png)  


4.4 将时间窗口设置为1  
```python
# 设置duration=1,相当于放大
raw.plot(start=5, duration=1)
plt.show()
```
![时间窗口为1](resources/MNE/021.png)  
*提示:这里说的放大和缩小是什么意思,其实就是说当前显示的窗口大小是固定的,同一个窗口你要显示的时间窗口越长即内容越多是不是图像内容就需要缩小,要显示的时间窗口越小即内容越少是不是图像就显得越大,就是这个意思*  

5.读取Raw数据  
可以发现通过`read_raw_eeglab`方法得到的数据实际上就是一开始介绍的Raw数据结构,也就是说在EEG,Raw实际上是一种基础的数据结构;参考[[MNE#1mne中数据结构raw及其用法简介]]  
通常Raw数据的访问方式为`data, times = raw[picks, time_slice]`其中picks是根据条件挑选出来的索引,time_slice是时间片  
```python
# 获取1-3秒内的EEG数据(单位是频率,这个在前面的章节也介绍过了,可以回看)
# 获取前5条,时间从1秒开始到3秒为止的数据,对应代码为raw[:5,int(sfreq*1):int(sfreq*3)]
sfreq = raw.info['sfreq']
data, times = raw[:5, int(sfreq * 1):int(sfreq * 3)]
plt.plot(times, data.T)
plt.show()
```
![Raw数据](resources/MNE/022.png)  

## 5.3 .locs文件读取  
1.首先查看原始数据中的通道名称  
```python
import os
import mne
import matplotlib.pyplot as plt

fname = "/home/lorianjay/root/document/ComputerScience/DataSet/eeglab/sample_data/eeglab_data.set"

# 通过mne.io.read_raw_eeglab来读取.set文件,得到原始数据对象
raw = mne.io.read_raw_eeglab(fname, preload=False)

# 原始数据的通道
print(raw.info['ch_names'])
# 输出结果为:['FPz', 'EOG1', 'F3', 'Fz', 'F4', 'EOG2', 'FC5', 'FC1', 'FC2', 'FC6', 'T7', 'C3', 'C4', 'Cz', 'T8', 'CP5', 'CP1', 'CP2', 'CP6', 'P7', 'P3', 'Pz', 'P4', 'P8', 'PO7', 'PO3', 'POz', 'PO4', 'PO8', 'O1', 'Oz', 'O2']
```

~~2.映射电极位置~~  
*提示:教程中的结果打印出来并不是电极位置,所以原教程这里对原始数据中的通道名进行了重命名操作,而我这里的代码直接就是电极位置了,所以本节理论上没有参考价值了*  
```python
mapping = {
    'EEG 000': 'FPz', 'EEG 001': 'EOG1', 'EEG 002': 'F3', 'EEG 003': 'Fz',
    'EEG 004': 'F4', 'EEG 005': 'EOG2', 'EEG 006': 'FC5', 'EEG 007': 'FC1',
    'EEG 008': 'FC2', 'EEG 009': 'FC6', 'EEG 010': 'T7', 'EEG 011': 'C3',
    'EEG 012': 'C4', 'EEG 013': 'Cz', 'EEG 014': 'T8', 'EEG 015': 'CP5',
    'EEG 016': 'CP1', 'EEG 017': 'CP2', 'EEG 018': 'CP6', 'EEG 019': 'P7',
    'EEG 020': 'P3', 'EEG 021': 'Pz', 'EEG 022': 'P4', 'EEG 023': 'P8',
    'EEG 024': 'PO7', 'EEG 025': 'PO3', 'EEG 026': 'POz', 'EEG 027': 'PO4',
    'EEG 028': 'PO8', 'EEG 029': 'O1', 'EEG 030': 'Oz', 'EEG 031': 'O2'
}
# 根据映射名对原始数据中的通道名进行重命名
raw.rename_channels(mapping)
```

3.读取locs文件  
利用`mne.channels.read_custom_montage()`读取`.locs`文件  
```python
import os
import mne
import matplotlib.pyplot as plt

basePath = "/home/lorianjay/root/document/ComputerScience/DataSet/eeglab/sample_data"

# 通过mne.io.read_raw_eeglab来读取.set文件,得到原始数据对象
raw = mne.io.read_raw_eeglab(os.path.join(basePath, "eeglab_data.set"), preload=False)

# 读取.locs文件,.locs文件记录的是电极头皮位置
montage = mne.channels.read_custom_montage(os.path.join(basePath, "eeglab_chan32.locs"))
# 设置脑电图中传感器配置(电极位置配置)
raw.set_montage(montage)

# 打印设置电极位置后的通道名
print(raw.info['ch_names'])
# 输出结果为 ['FPz', 'EOG1', 'F3', 'Fz', 'F4', 'EOG2', 'FC5', 'FC1', 'FC2', 'FC6', 'T7', 'C3', 'C4', 'Cz', 'T8', 'CP5', 'CP1', 'CP2', 'CP6', 'P7', 'P3', 'Pz', 'P4', 'P8', 'PO7', 'PO3', 'POz', 'PO4', 'PO8', 'O1', 'Oz', 'O2']
```

4.绘制电极位置  
```python
# 绘制电极位置(在3的基础上添加如下代码)
raw.plot_sensors()
plt.show()
```
![绘制电极位置](resources/MNE/023.png)  

5.绘制通道图并在对应位置上显示通道名称  
```python
# 绘制通道位置图,并对应位置上显示通道名称(把4的代码改成下述代码)
raw.plot_sensors(show_names=True)
plt.show()
```
![绘制通道+位置](resources/MNE/024.png)  

6.绘制各通道的功率谱密度  

6.1 案例1  
```python
# 绘制各通道的功率谱密度(将上述代码替换)
raw.plot_psd()
plt.show()
```
![绘制各通道的功率谱密度](resources/MNE/025.png)  

6.2 案例2  
```python
# 绘制采样频率在30Hz到64Hz之间,且只考虑40s到50s之间的所有通道的PSD
raw.plot_psd(fmin=30, fmax=64, tmin=40,tmax=50.0,spatial_colors=True)
plt.show()
```
![控制采样频率](resources/MNE/026.png)  

6.3 案例3  
```python
# 绘制采样频率在30Hz到64Hz之间,且只考虑40s到50s之间的所有通道的平均PSD
raw.plot_psd(fmin=30, fmax=64, tmin=40,tmax=50.0,average=True)
plt.show()
```
![控制采样频率+平均](resources/MNE/027.png)  

# 6.Python读取.edf文件  
**目录:**  
6.1 概述  
6.2 读取EDF文件  

## 6.1 概述  
1.概述  
EDF全称European Data Format,是一种标准<font color="#FF00FF">文件格式</font>,用于交换和存储医疗时间序列,该格式文件能够<font color="#00FF00">存储多通道的数据,允许每个信号拥有不同的采样频率</font>  
在内部,它包括标题和一个或多个数据记录,标题包含一些一般信息(患者标识,开始时间等)以及每个信号的技术规格(校准,采样率,过滤等),编码为ASCII字符,数据记录包含小端16位整数的样本,因此<font color="#00FF00">EDF也是多导睡眠图(PSG)录音的流行格式</font>  

## 6.2 读取EDF文件  
1.方法原型  
python读取edf文件,可以通过mne实现  
```python
mne.io.read_raw_edf(input_fname,
                    montage='deprecated', 
                    eog=None,
                    misc=None,
                    stim_channel='auto',
                    exclude=(), 
                    preload=False, 
                    verbose=None)
```
* input_fname:edf文件存放地址
* montage='deprecated':已弃用
* eog:通道名称或应指定为EOG通道的索引列表,值应对应于文件中的电极,默认为无
* misc:通道名称或应指定为MISC通道的索引列表,值应对应于文件中的电极,默认为无
* stim_channel:默认为"auto",这意味着将名为"status"或"trigger"(不区分大小写)的通道设置为STIM
    * 如果为str(或str列表),则所有与名称匹配的通道均设置为STIM;
    * 如果为int(或int列表),则将对应于索引的通道设置为STIM
* exclude:要排除的通道名称,这在读取具有不同采样率的数据时会有所帮助,以避免不必要的重采样
* preload:如果为True,则数据将被预加载到内存中(这样可以加快数据的索引)
  * 如果preload是字符串,则该字符串为数据存放在硬盘中的路径地址(速度较慢,需要较少的内存)

2.引入依赖  
```python
import mne
from mne.datasets import eegbci
import matplotlib.pyplot as plt
```

3.加载edf文件  
```python
# 下载受试者1的第3段数据(约2分钟,包含事件标记)
raw_fnames = eegbci.load_data(subjects=1, runs=[3])
raw = mne.io.read_raw_edf(raw_fnames[0], preload=False)
```
*提示:原教程的文件实际上是没有的,所以这里使用PhysioNet的EEG Motor Movement/Imagery数据集*  

4.获取原始数据中的事件  
```python
events_from_annot, event_dict = mne.events_from_annotations(raw)
print(event_dict)
print(events_from_annot)
# 输出结果为  
# Used Annotations descriptions: ['T0', 'T1', 'T2']
# {'T0': 1, 'T1': 2, 'T2': 3}
# [[    0     0     1]
# [  672     0     3]
# [ 1328     0     1]
# [ 2000     0     2]
# [ 2656     0     1]
# [ 3328     0     2]
# [ 3984     0     1]
# [ 4656     0     3]
# [ 5312     0     1]
# [ 5984     0     3]
# [ 6640     0     1]
# [ 7312     0     2]
# [ 7968     0     1]
# [ 8640     0     2]
# [ 9296     0     1]
# [ 9968     0     3]
# [10624     0     1]
# [11296     0     2]
# [11952     0     1]
# [12624     0     3]
# [13280     0     1]
# [13952     0     3]
# [14608     0     1]
# [15280     0     2]
# [15936     0     1]
# [16608     0     2]
# [17264     0     1]
# [17936     0     3]
# [18592     0     1]
# [19264     0     2]]
```
可以发现事件ID有1,2,3分别对应注释['T0','T1','T2']一共有30个事件  
上述代码中的字典,左侧的是对应注释,右侧的是ID  

5.根据事件ID获取对应事件  
```python
# 字典,左侧的是对应注释,右侧的是ID  
custom_mapping = {'T1': 2, 'T2': 3}
(events_from_annot,event_dict) = mne.events_from_annotations(raw,event_id=custom_mapping)
print(event_dict)
print(events_from_annot)
# 输出结果为
# Used Annotations descriptions: ['T1', 'T2']
# {'T1': 2, 'T2': 3}
# [[  672     0     3]
#  [ 2000     0     2]
#  [ 3328     0     2]
#  [ 4656     0     3]
#  [ 5984     0     3]
#  [ 7312     0     2]
#  [ 8640     0     2]
#  [ 9968     0     3]
#  [11296     0     2]
#  [12624     0     3]
#  [13952     0     3]
#  [15280     0     2]
#  [16608     0     2]
#  [17936     0     3]
#  [19264     0     2]]
```

6.绘制事件图  

6.1 fig  
```python
fig = mne.viz.plot_events(events_from_annot, sfreq=raw.info['sfreq'],first_samp=raw.first_samp, event_id=event_dict)
fig.subplots_adjust(right=0.7)
```
![fig](resources/MNE/028.png)  

6.2 epoch  
```python
epochs = mne.Epochs(raw, events=events_from_annot, event_id=event_dict)
epochs.plot_image()
```
![epoch](resources/MNE/029.png)  

6.3 raw数据  
```python
# 获取采样频率
sfreq = raw.info['sfreq']
# 获取索引为m到n的样本,每个样本从第k次到第h次.
# data,times=raw[m:n,k:h]
# 其中data为索引为m到n的样本,每个样本从第k次到第h次.
# times是以第k次采样的时间作为开始时间,第h次采样时的时间为结束时间的时间数组
data, times = raw[:3, int(sfreq * 1):int(sfreq * 3)]
plt.plot(times, data.T)
plt.title("Sample channels")
plt.show()
```
![Raw数据](resources/MNE/030.png)  
*解释:获取0-2一共3个样本,获取每个样本的第1秒到第3秒的数据*  

# 7.参考电极简介  
**目录:**  
7.1 概述  
7.2 设置脑电图参考  
7.3 参考电极的案例  


## 7.1 概述  
1.参考电极  
安置在头皮上的电极为<font color="#FF00FF">作用电极</font>(active electrode),放置在身体相对<font color="#FF00FF">零电位点</font>的电极即为<font color="#FF00FF">参考电极</font>(reference electrode),也称为标准电极,<font color="#00FF00">记录到的脑电信号即是作用电极与参考电极的差值(电位差)</font>  
*提示:脑电记录的是<font color="#FF00FF">电位差</font>*  

2.零电位点理论  
如果身体上真有一个<font color="#FF00FF">零电位点</font>,将参考电极放置于这个点,那么头皮电极与它之间的电位差,就等于头皮电极自身电位变化的绝对值;但这个零电位点在理论上指的是机体浸在电解质液中时、距离机体无限远的点-所以现实中根本拿不到  
所以现实只能取"距离脑尽可能远"的身体某一点作参考,如果选躯干或四肢,脑电中就会混进波幅比脑电大的多的心电,所以实际选的是<font color="#00FF00">耳垂、鼻尖、锁骨、乳突</font>这些"离脑不算太远、又相对远离心脏"的位置  
但其实上述这些位置也有缺点,比如:鼻尖参考电极由于易出汗而产生基线不稳的伪迹,乳突部、下颌部等参考电极也可引起心电图、血管波动等伪迹;耳垂电极可能很容易移动,信号与头部同侧的电极更相似  
也可采用Cz附近的记录点作为参考电极,将M1和M2两个乳突位置也作为脑电记录点,这样有助于系统观察乳突部的脑电特征  

3.硬件层面  
即使操作者没有专门指定哪个电极作参考,EEG记录硬件仍然会自动把某个头皮电极当作参考,记录软件对此有两种处理方式:  
(1) 显示出来:该参考电极对应的通道显示为一条完全平坦的线(因为自己减自己等于零)  
(2) 不显示:软件在显示前先减去所有信号的平均值(平均参考),于是看起来好像"没有参考电极"一样  

## 7.2 设置脑电图参考  
1.概述  
本节介绍如何在MNE-Python中设置或更改EEG参考  

2.代码示例  
```python
# 指定用于EEG信号的参考
set_eeg_reference(self, 
                  ref_channels='average',
                  projection=False, 
                  ch_type='auto', 
                  verbose=None)
```

3.解释  
3.1 参数
* `ref_channels`:参数类型为String数组或单个String
  * 现在有很多电极,那么现在要在所有电极中选择一个或多个电极来充当参考电极,参考电极的作用就是给作用电极作差的,比如指定`ref_channels=['M1', 'M2']`则M1和M2这两个电极作为参考端去和其余电极做差,被指定为参考的电极,在结果里通常就不再作为独立的记录通道出现了
  * 如果要应用平均参考,就在此处指定`average`(默认值),和指定具体的电极不同,`average`<font color="#00FF00">直接把所有EEG通道电位的平均值当作参考端</font>(即该平均值作为作用电极的差)  
  * 如果指定了空列表,则表示已假定该数据已经具有正确的引用,并且MNE将不会尝试对该数据进行任何重新参考(不让作用电极发生任何改变)
* `projection`:参数类型为bool-默认值为False
  * 仅在`ref_channels`为`average`时才有意义
    * 如果projection = True,则将平均参考作为projection(投影算子)添加,并且不应用于数据(后面可以使用apply_proj()方法应用)
    * 如果projection = False,则将平均参考直接应用于数据(数据被改写)
  * 如果ref_channels不是'average',则projection必须设置为False(即只有平均参考才支持projection形式)
* ch_type:参数类型为String
  指定对哪类通道做参考,可以选择的值为:`'auto'`、`'eeg'`、`'ecog'`、`'seeg'`
  如果选择'auto',则会选择(按此顺序)找到的第一个eeg,ecog或seeg的通道类型

3.1.1 projection的补充说明  
projection投影算子,一般用于<font color="#00FF00">去除伪迹</font>,它是一个<font color="#00FF00">预先算好的线性变换规则</font>,比如执行了代码`raw.set_eeg_reference(ref_channels='average', projection=True)`后,MNE做的事情是,计算出"平均参考"这个线性变换并将其作为一个projection对象存进`raw.info['proj']`里,此时`raw.get_data()`拿到的数据完全没变化,但是projection目前已经处于已注册、未激活的状态,也就是说数据还没更改,只是往对象里面添加了一条以后可以执行的线性变换规则  
只有当真正执行`raw.apply_proj()`的时候,MNE才会把`info['proj']`里的投影作用到数据上,数据被改写为平均参考  
也就是说当`ref_channels`设置为`average`时,并不会立即作用平均参考这个变换,而是会看`projection`的参数,如果为False就立即将其作用到数据上,如果为True就暂时不作用等后续的`raw.apply_proj()`  
这样的好处是在真正执行之前可检查、可删除  

3.1.2 ch_type的作用  
MNE的数据对象(Raw/Epochs/Evoked)里,通道是分类型的,比如一个文件里可能同时有,EEG通道(头皮脑电)、ECoG通道(皮层脑电,电极直接贴在皮层上)、SEEG通道(立体定向脑电,电极植入脑内)等其它通道
`set_eeg_reference`顾名思义主要处理EEG,但MNE把它做成了通用接口可以给EEG/ECoG/SEEG任一类做参考,所以`ch_type`参数设置的就是这一次要参考哪一类通道,选`auto`的时候MNE会按固定顺序从数据里面找,找到第一个存在的类型就用它  

3.2 返回值
Raw对象实例、或Epochs对象实例、或Evoked对象实例

3.3 注意事项
* 如果请求的参考不是平均参考,则此函数将移除任何预先存在的平均参考投影
* 在源定位期间,EEG信号应具有平均参考值
* 为了应用参考,必须预先加载数据,如果ref_channels ='average'且projection = True,则无需执行此操作
* 对于一般参考,如果在info['bads']中设置了错误的EEG频道,则会自动排除这它们

## 7.3 参考电极的案例  






# A.附录  
*提示:本教材来源于[脑机接口社区](https://mp.weixin.qq.com/s/KmUlAsyUVJ3_2OuxLdBMCA)*  