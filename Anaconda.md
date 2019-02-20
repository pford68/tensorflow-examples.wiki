## What is it?
A platform for developing, testing, and training on a single machine, enabling individual data scientists to:
* Quickly download 1,500+ Python/R data science packages
* Manage libraries, dependencies, and environments with Conda
* Develop and train machine learning and deep learning models with scikit-learn, TensorFlow, and Theano
* Analyze data with scalability and performance with Dask, NumPy, pandas, and Numba
* Visualize results with Matplotlib, Bokeh, Datashader, and Holoviews

## Setup
### Docker Image
```bash
docker pull continuumio/anaconda3
docker run -i -t continuumio/anaconda3 /bin/bash
```

Alternatively, you can start a Jupyter Notebook server and interact with Anaconda via your browser:
```bash
docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "/opt/conda/bin/conda install jupyter -y --quiet && mkdir /opt/notebooks && /opt/conda/bin/jupyter notebook --notebook-dir=/opt/notebooks --allow-root --ip='0.0.0.0' --port=8888 --no-browser"
```
* When it starts up, you will see a message like:  
   ```bash
       To access the notebook, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/nbserver-6-open.html
    Or copy and paste one of these URLs:
        http://(7fd78a365c55 or 127.0.0.1):8888/?token=<some token>
    ```
* Then you can access the Jupyter web interface at localhost:8888/?token=<some token>
* Note the `--allow-root` in the shell command above.  Without it, the container will complain about running with root and exit.
* Some instructions use the `--ip='*'` flag.  The container failed to start up with the following error for me:
  ```bash
  ValueError: '' does not appear to be an IPv4 or IPv6 address
  ```
  To start, I had to use `0.0.0.0` for the ip address.

## References
* https://github.com/jupyter/notebook/issues/3946
* https://hub.docker.com/r/continuumio/anaconda3