error such as...  
module 'tensorflow' has no attribute 'GPUOptions', 'Session', which is for **tensorflow v1**.   
Use following code to import tensorflow v1.   
```
import tensorflow.compat.v1 as tf
tf.disable_v2_behavior()
```
