1. install bazel： [reference](https://docs.bazel.build/versions/main/install-os-x.html)

2. 
```console
~$ cd tensorboard
~$ bazel run tensorboard/plugins/projector/vz_projector:standalone
```
3. Open `http://localhost:6006/standalone.html`.  
> *Noted that https will report error*

2022.06.02
todo：
1. Color the background point
2. display the selected points
3. redesign confirmed point， noisy data，


