You will need to install the actual TensorBoard server which is shipped within Tensorflow in order to launch the visualization server.

Once the dependencies are installed, you need to define a log directory for TensorBoard in the `configuration` file of your experiment to enable TensorBoard logging. The logging frequency is the same as terminal logging frequency, defined by `train.disp_freq` option (default: 30 batches).                                                           

```
[train]
..
tensorboard_dir: ~/tb_dir                                  
```

![tensorboard](https://github.com/lium-lst/nmtpytorch/blob/master/docs/tensorboard.png?raw=true "tensorboard")