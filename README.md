# -
基于大语言模型的无人机任务理解与轨迹跟踪。  采用轻量化Qwen3-0.6B模型，结合专业指令数据集与LoRA微调，实现自然语言理解、任务识别及参数提取。底层采用四旋翼六自由度动力学模型与PID控制算法，实现目标点到达、圆形轨迹、矩形轨迹、S形轨迹、螺旋线、连续航点、原地旋转及返航等13类空间任务。

1. 安装依赖
解压源码，在包含 app.py 的目录下打开 PowerShell，执行：
python -m pip install -r requirements.txt


2. 启动 GUI
python app.py


浏览器打开：

http://127.0.0.1:8770

此时无需下载大模型，就可以通过预设任务进行三维飞行演示。
3. 安装大模型训练依赖
python -m pip install -r requirements-train.txt


检查 GPU 是否可用：
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU')"


如果已经安装适配显卡的 PyTorch，不需要重新安装。
4. 下载与训练模型
在 GUI 顶部依次操作：
1. 下载模型：Qwen3-0.6B。
2. 快速训练：检查训练流程是否正常。
3. 正式训练：进行 LoRA 微调。
4. 查看训练曲线及模型评估结果。
5. 加载微调后的模型。
6. 输入自然语言指令，解析并执行。
5. 示例指令
任务	自然语言指令
定点飞行	飞到坐标（2，3，1.5）
圆形轨迹	飞一个半径2米、高度1.5米的圆
矩形轨迹	飞一个长4米、宽2米的矩形
原地旋转	原地旋转360度
S形轨迹	飞一个S形轨迹
螺旋轨迹	飞一个上升螺旋线轨迹
八字轨迹	飞一个八字形轨迹
椭圆轨迹	飞一个椭圆形轨迹
连续航点	依次飞经指定的三个航点
悬停	原地悬停5秒
起飞	起飞到2米高度
降落	原地降落
返航	返回起飞点

6. 后续再次运行
依赖和模型安装完成后，每次只需要执行：
python app.py


打开 http://127.0.0.1:8770 即可。

注意：预设任务仿真与 Qwen 自然语言推理是独立的功能。要实现真正的大模型任务理解，需要先下载并加载模型；要使用领域微调后的模型，则需要实际完成训练。
https://github.com/user-attachments/assets/52076da8-1706-44df-b6a2-2cc3a97bfe31

<img width="1290" height="1718" alt="7131e9668f69f81ab6f372487a1907ac" src="https://github.com/user-attachments/assets/6f06ff99-dbdb-4766-802f-d155330b0e76" />
<img width="752" height="752" alt="d7b9cba61ac04c1b6784ccd09bf36060" src="https://github.com/user-attachments/assets/f911cc41-6c74-4825-987b-8dc679440eea" />
