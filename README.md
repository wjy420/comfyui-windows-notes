# ComfyUI 基础用法

这是一份面向 Windows 用户的 ComfyUI 基础使用笔记，主要记录本地部署、依赖安装、启动参数、模型目录共享、图片保存命名和常见问题处理方法。

内容来自个人学习与部署过程中的整理，适合用作快速检查清单。ComfyUI、PyTorch、CUDA、Python 版本和插件生态更新较快，实际执行命令前请结合自己的系统环境和官方文档确认版本。

## 适合读者

- 想在 Windows 上本地部署 ComfyUI 的用户
- 需要整理 Python、Conda、PyTorch、CUDA、FFmpeg 等环境依赖的用户
- 想记录 ComfyUI 启动参数、局域网访问、模型共享和常见问题处理方法的用户

## 内容目录

- [ComfyUI 项目地址](#comfyui-项目地址)
- [本地部署 Windows](#本地部署windows)
- [启动参数](#启动参数)
- [应用](#应用)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可](#许可)

## 使用提醒

- 命令中的本地路径仅作为示例，请替换为自己的实际安装目录。
- 安装 PyTorch、xformers 前，建议先确认显卡驱动、CUDA 和 Python 版本。
- 修改代理、环境变量、插件安全等级前，建议先理解它们的影响范围。
- 局域网访问 ComfyUI 时，请注意本机防火墙和网络安全。

## ComfyUI 项目地址

[ComfyUI 官网](https://www.comfy.org/zh-cn/)



**GitHub 地址：**

https://github.com/comfyanonymous/ComfyUI



**这三个核心依赖项在单独的存储库中维护：**

- [ComfyUI\_frontend](https://github.com/Comfy-Org/ComfyUI_frontend/) \- 前端界面和交互功能

- [workflow\_templates](https://github.com/Comfy-Org/workflow_templates) \- 预构建的工作流模板

- [comfyui\-embedded\-docs](https://github.com/Comfy-Org/embedded-docs) \- 节点帮助文档



## 本地部署 Windows

### 代理

**1\.配置 Git 使用代理**

```Plain Text
**设置git代理**
git config --global http.proxy 127.0.0.1:7890
git config --global https.proxy 127.0.0.1:7890

**查看git代理**
git config --global --get https.proxy
git config --global --get http.proxy

**取消git代理**
git config --global --unset https.proxy
git config --global --unset http.proxy
git config --global --edit(可选)(一次性移除所有的代理设置)
```

**2\.设置操作系统级别的环境变量****\(临时\)**

```Plain Text
**只对当前命令行会话有效**
set http_proxy=127.0.0.1:7890
set https_proxy=127.0.0.1:7890

**当前会话中立即取消**
set http_proxy=
set https_proxy=
```

**3\.排除不需要代理的地址****\(临时\)**

```Plain Text
set NO_PROXY=127.0.0.1
set NO_PROXY=127.0.0.1,localhost,.example.com
```

### 前置软件安装

**python**：[下载页面](https://www.python.org/)



**git安装**：[下载页面](https://git-scm.com/)



**Visual Studio**：[下载页面](https://visualstudio.microsoft.com/zh-hans/)



> 勾选python开发，使用c\+\+的桌面开发，使用c\+\+的移动开发
> 
> 

**FFmpeg**：[下载页面](https://ffmpeg.org/)



> 将bin文件地址设置到环境变量
> 
> 



### 虚拟环境创建

**直接创建**

**指定python版本**

```Plain Text
python3.12 -m venv ComfyPython
```

**激活环境**

进入`Scripts`文件

```Plain Text
activate            #激活虚拟环境
deactivate          #退出虚拟环境
```

**下载并安装** [Miniconda](https://docs.conda.io/en/latest/miniconda.html)

**先添加系统环境变量**

> C:\\dev\\miniconda
> 
> C:\\dev\\miniconda\\Scripts
> 
> C:\\dev\\miniconda\\Library\\bin
> 
> CMD验证：`conda --version`
> 
> 

**指定python版本**

```Plain Text
conda create -n 环境名称 python=3.12
```

**激活环境**

先验证：`conda init`

```Plain Text
conda activate 环境名称
```

**验证版本**

```Plain Text
python --version
```

### ComfyUI 本体的安装和环境部署

#### 拉取 ComfyUI 本体

```Plain Text
cd /d D:\ComfyUI_123

git clone https://github.com/comfyanonymous/ComfyUI.git
```

#### 安装 GPU 依赖 PyTorch

[PyTorch官网](https://pytorch.org/)

`nvidia-smi`检查cuda版本

```Plain Text
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126

#可以指定torch版本
pip3 install torch==2.4.1+cu124 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

指定清华大学镜像源

```Plain Text
-i https://pypi.tuna.tsinghua.edu.cn/simple
```

#### xformers 部署

[xformers github地址](https://github.com/facebookresearch/xformers)

```Plain Text
pip install -U xformers --index-url https://download.pytorch.org/whl/cu129

pip install xformers==0.0.28  #容易编译失败
```

#### requirements 部署

```Bash
pip install -r D:\comfyui06\ComfyUI/requirements.txt
```

### 启动文件

```Plain Text
@echo off
cd /d "D:\ComfyUI\comfyui2.9\ComfyUI"
"D:\ComfyUI\comfyui2.9\python3.12\python.exe" main.py --auto-launch
pause
```

## 启动参数

方法一：

```Plain Text
@echo off
cd /d "D:\ComfyUI\comfyui2.9\ComfyUI"
"D:\ComfyUI\comfyui2.9\python3.12\python.exe" main.py --auto-launch
pause
```

方法二

首先在环境目录下的python312\.\_pth文件第一行添加`../ComfyUI`

```Plain Text
.\python3.12\python.exe -s ComfyUI\main.py --auto-launch
pause
```

**修改端口：**

```Plain Text
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --port 8184
pause
```

## 应用

`pip cache purge`清理pip缓存

`git pull`更新节点\(需要进入具体节点文件夹\)

### 模型共享

mklink /D F:\\comfyui06\\ComfyUI\\models D:\\fszx\\ComfyUI\\models

命令    空格         本体文件夹地址       空格     模型文件夹地址

### 图像保存节点

图像保存：

种子\+序号命名：%KSampler\.seed%

图片宽高\+序号命名：%Empty Latent Image\.width%x%Empty Latent Image\.height%

年月日：%date:yyyy\-MM\-dd%

时分秒：%date:hhmmss%

常德/image\_

## 常见问题

### 安全限制无法安装插件

`D:\ComfyUI\ComfyUI_windows_portable\ComfyUI\user\__manager`目录下的`config.ini`文件

将`security_level = normal`改为`security_level = weak`

### 如何在局域网中访问 ComfyUI

#### 方法一：ComfyUI Desktop 桌面版

1. 打开 ComfyUI Desktop

2. 进入 设置 \-\> 服务器配置

3. 找到”网络”部分

4. 将”监听地址”从 `127.0.0.1` 改为 `0.0.0.0`

5. 保持默认端口 `8000`（如有需要可以修改）

6. 重启 ComfyUI Desktop

完成这些步骤后，你可以通过以下地址从局域网其他设备访问 ComfyUI：

```Plain Text
http://<主机IP地址>:8000
```

将 `<主机IP地址>` 替换为你电脑的局域网 IP 地址（例如 `192.168.1.100`）

#### 方法二：ComfyUI Portable 便携版

1. 在 ComfyUI 文件夹中找到 `run_nvidia_gpu.bat` 文件

2. 右键编辑该文件

3. 找到包含 `python main.py` 的行

4. 添加 `-listen` 参数

```Plain Text
python main.py --listen
```

5. 保存文件并重启 ComfyUI

然后你可以使用相同的 URL 格式从其他设备访问：

```Plain Text
http://<主机IP地址>:8188
```

注意便携版默认使用 `8188` 端口。

#### 如何查看本机局域网 IP 地址

##### Windows 系统

**方法一：使用命令提示符**

1. 打开命令提示符

2. 输入 `ipconfig`

3. 在网络适配器下找到 “IPv4 地址”

**方法二：使用设置界面**

1. 打开 Windows 设置

2. 进入”网络和 Internet”

3. 点击当前使用的网络连接下的”属性”

4. 在网络属性中找到”IPv4 地址”

##### macOS 系统

**方法一：使用终端**

1. 打开终端

2. 输入 `ifconfig` 或 `ip addr`

3. 查找 “inet” 后面的 IP 地址

**方法二：使用系统偏好设置**

1. 点击苹果菜单，选择”系统偏好设置”

2. 点击”网络”

3. 在左侧边栏选择当前使用的连接（Wi\-Fi或以太网）

4. 在右侧状态区域可以看到 IP 地址

### 高级用法

#### 自动创建日期文件夹

如果你想让输出文件按日期自动归类：

1. 在 Save Image 节点中将 filename\_prefix 转换为输入

2. 使用 Primitive 节点连接到 filename\_prefix

3. 在 Primitive 节点中使用格式：%date:yyyy\-MM\-dd%/ComfyUI

这样会自动创建格式如 2024\-03\-21/ComfyUI\_xxxxx\.png 的文件结构。

## 贡献

欢迎通过 Issue 或 Pull Request 补充更清晰的安装步骤、版本兼容信息、常见错误处理方法和链接修正。

提交修改前建议：

- 尽量说明测试过的 Windows、Python、CUDA、PyTorch 版本
- 命令示例保持可复制
- 避免提交账号、Token、密钥、代理订阅等敏感信息

## 许可

本仓库中的原创笔记内容采用 [Creative Commons Attribution 4.0 International](./LICENSE) 许可协议发布。

第三方项目、工具和文档的版权归各自原作者所有。本仓库只做学习笔记整理与链接索引。
