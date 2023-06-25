# 使用教程

观看此文档前请确保你已完成了环境配置
# 1.自动标注（使用视频文件或网络流）
## 1.1 自动标注
首先运行自动标注程序
```bash
#使用本地视频
python main.py --type local_video --video path_to_your_video
#使用网络流(目前暂时只支持bilibili直播流)
python main.py --type local_video --video path_to_your_video
```

## 1.2 图片去重
```bash
python compare.py --root_dir path_to_your_image_dir --save_path path_to_your_dst_dir --sim_thres 0.95
```
运行此步时请注意图像目录中不要包含标签文件，否则会报错,执行此步前请先行使用`trans_txt.py`移动标注文件

`sim_thres`可灵活调整，越大保留的图像越多

## 1.3 人工图像检查
```bash
python observe.py
```
该脚本使用ChatGPT生成，可直接GUI操作。
在弹出界面中依次指定`Input Directory`和`Output Directory`后，便会弹出GUI界面。

![Observe_GUI](images/observe_gui.png)

图像为目前图像，按Skip(→键)跳过该图像，按Save(↓键)保存该图像到`Output Directory`.

## 1.4 标签移动
```bash
python trans_txt.py --src_dir path_to_your_src_dir --dst_dir path_to_your_dst_dir
python autoremove.py --dir path_to_your_dir
```

