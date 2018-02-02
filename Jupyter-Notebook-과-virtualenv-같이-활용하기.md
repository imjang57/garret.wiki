# Jupyter Notebook 과 virtualenv 같이 활용하기

Install virtualenv :

```bash
$ pip install virtualenv
```

Install Jupyter Notebook :

```bash
$ pip install jupyter
$ jupyter --paths
config:
    /Users/youngho/.jupyter
    /usr/local/Cellar/python3/3.6.4_2/Frameworks/Python.framework/Versions/3.6/etc/jupyter
    /usr/local/etc/jupyter
    /etc/jupyter
data:
    /Users/youngho/Library/Jupyter
    /usr/local/Cellar/python3/3.6.4_2/Frameworks/Python.framework/Versions/3.6/share/jupyter
    /usr/local/share/jupyter
    /usr/share/jupyter
runtime:
    /Users/youngho/Library/Jupyter/runtime
```

Create Python Virtual Environment :

```bash
$ virtualenv testenv
$ cd testenv
$ . bin/activate
(testenv) $
```

Check Virtual Environment python bin :

```bash
(testenv) $ which python
/Users/youngho/testenv/bin/python
```

Install `ipykernel` module :

```bash
(testenv) $ pip install ipykernel
```

Create new Jupyter Notebook kernel :

```bash
(testenv) $ mkdir /Users/youngho/Library/Jupyter/kernels/testenv-kernel
(testenv) $ cat > /Users/youngho/Library/Jupyter/kernels/testenv-kernel/kernel.json
{
    "argv": [ "/Users/youngho/testenv/bin/python", "-m", "ipykernel", "-f", "{connection_file}"],
    "display_name": "testenv-kerner",
    "language": "python"
}
```

Jupyter Notebook 에서 새로운 노트북을 생성할 때 testenv-kerner 이라는 커널이 새로 생성되었음을 확인할 수 있다.

# References

- https://songyunseop.github.io/post/2016/09/Using-Jupyter-inside-virtualenv/