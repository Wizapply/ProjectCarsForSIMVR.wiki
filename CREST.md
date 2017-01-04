# 概要
[Project Carsのフォーラム](http://forum.projectcarsgame.com/showthread.php?30903-HowTo-Shared-Memory-(API)-App)
で紹介されている[CREST](https://github.com/NLxAROSA/CREST)はProject Carsのデータ取得用のローカルweb APIサーバである。

# 入手
バイナリだけで良いのなら[公式](https://cars-rest-api.com/)から取得できる

# ビルド
[github](https://github.com/NLxAROSA/CREST)からソースを入手できる。  
masterをビルドしても値の取得ができなかったが、1.0ブランチからなら取得できた。なので以下は1.0ブランチでのビルド方法を記載する。  

そのままではビルドできないので[zlib公式](http://www.zlib.net)
からコンパイル済みのlibを取得する。  

1.0ブランチでは
プラットフォームツールセットがVS2013になっているのでVS2015にする。  
パスが通っていないのでincludeとlibへのパスを通す。  

# 実行結果

実行すると[この](https://cars-rest-api.com/files/json.txt)ような結果が得られる。  

