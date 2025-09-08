# 在使用gradio构建的webui时，有时候，点击按钮之后，哟与fallback函数需要执行很长时间，导致对应的输出端口直接显示error，而在后端的terminal中有没有任何报错信息

该问题是由于gradio的依赖httpx的默认timeout时间过短导致的，可以通过修改`.venv/lib/python3.10/site-packages/httpx/_config.py`中的`DEFAULT_TIMEOUT_CONFIG`来解决


# fairseq不兼容新版pytoch(需要显示指定weights_only=False)

修改/data/zxp/Project/so-vits-svc/.venv/lib/python3.10/site-packages/fairseq/checkpoint_utils.py", line 315的torch.load函数，添加weights_only=False参数