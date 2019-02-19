TensorBoard visualizes your output in a graph.

## Output
In your program, use `tf.summary.FileWriter` to send graph output to an output directory.
```python
tf.summary.FileWriter('log_simple_stats', sess.graph)
```
* The first argument is the name of the output directory.
* The second is the session's graph.

## Launching
```bash
tensorboard --logdir=<relative path to output directory>
```
* Path is relative to current directory.
  ```
  tensorboard --logdir=log_simple_stats
  ```

Then navigate to http://localhost:6006/#events to see the visualization.
