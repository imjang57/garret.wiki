# Jupyter Notebook Troubleshooting

## Tornado 버전 호환성 문제

Jupyter Notebook 실행 시 notebook 에서 python kernel 이 제대로 연결되지 않아 python code 를 실행하면 계속 Hang 걸리는 경우가 있다.

이 이슈가 발생했을 때 주요 package version 은 아래와 같았다.

- jupyter: 1.0.0
- jupyter-core: 4.4.0
- jupyter-console: 6.0.0
- notebook: 5.7.4
- ipython: 7.3.0
- ipykernel: 5.1.0
- jupyterlab: 0.35.4
- tornado: 6.0.0

Jupyter Notebook 실행 시 아래와 같이 로그가 남는다:

```
[I 14:50:38.546 NotebookApp] Creating new notebook in
[I 14:50:39.124 NotebookApp] Kernel started: 1a4d5f85-c5c6-4a05-97c9-4b882b1ed45d
[I 14:50:39.528 NotebookApp] Adapting to protocol v5.1 for kernel 1a4d5f85-c5c6-4a05-97c9-4b882b1ed45d
/home/ec2-user/users/rio/.pyenv/versions/3.7.2/envs/jupyter-notebook/lib/python3.7/site-packages/notebook/base/zmqhandlers.py:284: RuntimeWarning: coroutine 'WebSocketHandler.get' was never awaited
  super(AuthenticatedZMQStreamHandler, self).get(*args, **kwargs)
RuntimeWarning: Enable tracemalloc to get the object allocation traceback
[W 14:50:40.688 NotebookApp] Replacing stale connection: 1a4d5f85-c5c6-4a05-97c9-4b882b1ed45d:2c7d130bf5ba42cd8ac0e9a5424f2ebe
```

문제는 tornado 버전이었다. tornado 6.0.0 버전이 jupyter 와 맞지 않았기 때문에 제대로 연결이 되지 않았던 것이다. 아래와 같이 tornado 5.1.1 버전으로 다시 설치하면 문제가 해결된다.

```
pip uninstall tornado
pip install tornado===5.1.1
```

참고 URL: https://github.com/jupyter/notebook/issues/4437