# download 
1. install Bazel： [reference](https://docs.bazel.build/versions/main/install-os-x.html)

2.  download frontend and backend repos
```console
~$ cd git_space
# timevis
~$ git clone https://github.com/xianglinyang/DLVisDebugger.git
# active learning related
~$ git clone https://github.com/xianglinyang/ActiveLearning.git
# frontend
~$ git clone https://github.com/llmhyy/training-visualization-frontend.git
```
3. config
> We need to release timevis and active learning backend as python lib in the future. After that only download and import those lib would be enough.  

> 3.1 modify server.py line 32, put your local path of **DLVisDebugger** there
```console
~$ vim git_space/training-visualization-frontend/server/server.py
```
> 3.2 modify BackendAdapter.py line 17 and line 31, put your local path of **DLVisDebugger** and **Activelearning** there
```console
~$ vim git_space/training-visualization-frontend/server/BackendAdapter.py
```


4. Requirements to run backend are in ```requirements.txt``` under backend repo
```console
$ conda create -n timevis python=3.7
$ cd path/to/DLVisDebugger
$ pip -r install requirements.txt
```
# start

1. start backend
```console
~$(base) conda activate timevis
~$(timevis) cd training-visualization-frontend/server
~$(timevis) python server.py
```
2. start frontend
> no need of specified environment
```console
~$ cd training-visualization-frontend/tensorboard
~$ bazel run tensorboard/plugins/projector/vz_projector:standalone
```
3. Open `http://localhost:6006/standalone.html`.  
> *Noted that https will report error, replace with http*

2022.06.02
todo：
1. Color the background point
2. display the selected points
3. redesign confirmed point， noisy data，


