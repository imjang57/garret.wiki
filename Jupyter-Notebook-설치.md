# Jupyter Notebook 설치

Install Jupyter Notebook :

```bash
$ pip install jupyter
```

Create Jupyter Notebook configuration file :

```bash
$ jupyter notebook --generate-config
$ vi ~/.jupyter/jupyter_notebook_config.py
```

Modify `jupyter_notebook_config.py` :

```python
c.NotebookApp.notebook_dir = '/home/youngho/notebook-data'
c.NotebookApp.port = 1905
c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.open_browser = False
```

Run Jupyter Notebook :

```bash
$ jupyter notebook
```

Run Jupyter Notebook with other data directory :

```bash
$ jupyter notebook --notebook-dir /home/youngho/notebook-data
```
