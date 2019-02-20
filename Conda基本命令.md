# 1.前提配置号Anaconda环境变量

# 2.配置号conda国内清华或者中科大源地址

`conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/`  

`conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/`
 
`conda config --set show_channel_urls yes`

# 3.基本命令

conda list  //列出所有安装的包

conda upgrade --all  //对安装包进行升级到最新版本

## 3.1 包管理命令
//安装包
conda install package_name
例子：
 安装多包：conda install numpy scipy pandas
 指定版本：conda install numpy=1.10


## 3.2 管理环境
创建环境：conda create -n env_name list of packages
例如：conda create -n py3 python=3
激活环境：activate my_env
销毁环境：deactivate

## 3.3 保存和加载环境

保存环境：conda env export > environment.yaml
根据yaml文件创建环境：conda env create -f environment.yaml
列出环境：conda env list
删除环境：conda env remove -n env_name
