## Installation
### Python
1. Install with `pip`:
   ```
   pip install tensorflow
   ```
1. Import into your program:
   ```python
   import tensorflow as tf
   ```

### JavaScript
1. Install with NPM or yarn:
   ```
   npm install @tensorflow/tfjs
   ```
1. Import or `require` the module in your program:
   ```javascript
   const tf = require('@tensorflow/tfjs-node');
   ```

   ```javascript
   import * as tf from '@tensorflow/tfjs';
   ```

### Java
There is a Java API, but seems to be unstable as of this writing.  Below, we are installing it with Maven:

```xml
<dependency>
  <groupId>org.tensorflow</groupId>
  <artifactId>tensorflow</artifactId>
  <version>1.12.0</version>
</dependency>
```

## HelloWord

```python
import tensorflow as tf

'''
Final version of code from branch simplest-version.
See that branch for notes.
'''
# Creating a simple neuron
x = tf.constant(1.0, name='input')
w = tf.Variable(0.8, name='weight')
y = tf.multiply(w, x, name='output')

# Teaching the neuron
y_ = tf.constant(0.0, name='correct_value')
loss = tf.pow(y - y_, 2, name='loss')
train_step = tf.train.GradientDescentOptimizer(0.025).minimize(loss)

for value in [x, w, y, y_, loss]:
    tf.summary.scalar(value.op.name, value)

summaries = tf.summary.merge_all()

sess = tf.Session()
summary_writer = tf.summary.FileWriter('log_simple_stats', sess.graph)  # For viewing in TensorBoard

sess.run(tf.global_variables_initializer())
for i in range(100):
    summary_writer.add_summary(sess.run(summaries), i)
    sess.run(train_step)
```

## References
* https://www.tensorflow.org/install
* https://js.tensorflow.org/setup/
* https://www.tensorflow.org/install/lang_java
* https://www.safaribooksonline.com/oriole/hello-tensorflow-oriole