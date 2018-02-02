# Jupyter Notebook password 설정하기

Create Password Hash :

```bash
$ python3
Python 3.6.4 (default, Jan  6 2018, 11:51:59)
[GCC 4.2.1 Compatible Apple LLVM 9.0.0 (clang-900.0.39.2)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> from notebook.auth import passwd; passwd()
Enter password:
Verify password:
'sha1:3be7e73635d7:5dacc54dd10cac2582cb8319cc50a897eb2b957d'
>>>
```

Run Jupyter Notebook with password :

```bash
$ jupyter notebook --data-dir='/home/youngho/notebook-data' --NotebookApp.password='sha1:3be7e73635d7:5dacc54dd10cac2582cb8319cc50a897eb2b957d'
```

Edit config file `~/.jupyter/jupyter_notebook_config.py` :

```python
c.NotebookApp.password = 'sha1:3be7e73635d7:5dacc54dd10cac2582cb8319cc50a897eb2b957d'
```
