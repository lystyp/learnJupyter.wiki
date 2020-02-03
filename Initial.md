https://ithelp.ithome.com.tw/articles/10200046
主要看這個學

要安裝ipython
ipython是python的擴充版本的shell，他有一個notebook的library就是讓瀏覽器跟python結合，
Jupyter就是notebook做出來的，所以要安裝ipython跟jupyter

安裝完要執行的時候跑出一個error:
ImportError: cannot import name 'Type'
這是python 3.5的bug，解法:
it's because of the version of tornado and python 3.5
tornadoweb/tornado#2623
downgrade your tornado version to 5.1.1 and you'll be golden
pip install tornado==5.1.1
https://github.com/jupyter/kernel_gateway_demos/issues/63