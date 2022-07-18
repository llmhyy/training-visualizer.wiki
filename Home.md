# download bazel

1. install Bazel for mac： [reference](https://docs.bazel.build/versions/main/install-os-x.html). 

2. install Bazel for windows:[reference](https://docs.bazel.build/versions/main/install-windows.html) <br/>
   (1)[Install the prerequisites](https://www.microsoft.com/en-us/download/details.aspx?id=48145)<br/>
   (2)download the Bazel binary: [releases](https://github.com/bazelbuild/bazel/releases) | [bazel-3.2.0-windows-x86_64.exe](https://github.com/bazelbuild/bazel/releases/download/3.2.0/bazel-3.2.0-windows-x86_64.exe)<br/>
   (3) Set up environment  
      ```
      set PATH=%PATH%;<path to the Bazel binary>
      ```
      check the istallation is correct,try to run:
      ```
      bazel version
      ```
   (4) Installing compilers: download: [MSYS2 x86_64](https://www.msys2.org/)<br/>
       MSYS2 is a software distro and building platform for Windows. It contains Bash and common Unix tools (like grep, tar, 
       git).

      You will need MSYS2 to build, test, or run targets that depend on Bash. Typically these are genrule, sh_binary, sh_test, 
      but there may be more (e.g. Starlark rules). Bazel shows an error if a build target needs Bash but Bazel could not locate 
      it.
      [why MSYS2](https://docs.bazel.build/versions/main/install-windows.html)
      add environment variable: C:\msys64\usr\bin
      Open cmd with administrative privileges and install some environmental packages of msys2 in turn
      ```console
         pacmac -Su      
      ```

   
    ***tips:***
         1.use the branch "withoutBackend"
         2.[Using Bazel on Windows](https://docs.bazel.build/versions/main/windows.html#best-practices)<br/>
         3. Recommendation: Run Bazel from PowerShell.


example: ubuntu
```console
$ sudo apt install apt-transport-https curl gnupg
$ curl -fsSL https://bazel.build/bazel-release.pub.gpg | gpg --dearmor > bazel.gpg
$ sudo mv bazel.gpg /etc/apt/trusted.gpg.d/
$ echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
$ sudo apt update && sudo apt install bazel
```
to specify the version of bazel use ```sudo apt install bazel-5.2.0```. 

check whether installation successful
```console
$ bazel --version
```
2.  download frontend and backend repos
```console
$ cd git_space
# timevis
$ git clone https://github.com/xianglinyang/DLVisDebugger.git
# active learning related
$ git clone https://github.com/xianglinyang/ActiveLearning.git
# frontend
$ git clone https://github.com/llmhyy/training-visualization-frontend.git
```
3. config
> We need to release timevis and active learning backend as python lib in the future. After that only download and import those lib would be enough.  

> 3.1 modify server.py line 32, put your local path of **DLVisDebugger** there
```console
$ vim git_space/training-visualization-frontend/server/server.py
```
> 3.2 modify BackendAdapter.py line 17 and line 31, put your local path of **DLVisDebugger** and **Activelearning** there
```console
$ vim git_space/training-visualization-frontend/server/BackendAdapter.py
```


4. Requirements to run backend are in ```requirements.txt``` under backend repo.

conda downloading instruction from [here](https://docs.anaconda.com/anaconda/install/linux/). One simple instruction here:
```console
$ wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
$ bash Miniconda3-py39_4.12.0-Linux-x86_64.sh
```

```console
$ conda create -n timevis python=3.7
$ conda activate timevis
$ cd path/to/DLVisDebugger
$ pip install -r requirements.txt
```
User should customize the version of pytorch according to their machine. The default version of pytorch is 1.10.0+cu113. 
```console
$ conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch
```
Check which pytorch version to select from [here](https://pytorch.org/get-started/locally/)

5. download toy dataset to play with

```console
$ pip install gdown # for downloading large file from google drive
$ cd path/to/data_folder
$ gdown https://drive.google.com/u/1/uc?id=1vpavoxajCMr5bLNs5SmXV__pL4i37b6d
$ unzip toy_model.zip
$ rm toy_model.zip # (optional)in case low drive storage
$ cd resnet18_cifar10
$ sh run.sh
```
You can specify which gpu to use in config.py. If none, set ```"GPU"=None```. The default is ```"GPU"="0"```

# start

1. start backend
```console
$(base) conda activate timevis
$(timevis) cd training-visualization-frontend/server
$(timevis) python server.py
```
2. start frontend
> no need of specified environment
```console
$(timevis) cd training-visualization-frontend/tensorboard
$(timevis) bazel run tensorboard/plugins/projector/vz_projector:standalone
```
3. Open `http://localhost:6006/standalone.html`.  
  （windows sometimes may use 6007）
> *Noted that https will report error, replace with http*


