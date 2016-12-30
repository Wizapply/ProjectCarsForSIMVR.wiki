バイナリだけで良いのなら以下から取得できる
https://cars-rest-api.com/

http://forum.projectcarsgame.com/showthread.php?30903-HowTo-Shared-Memory-(API)-App  
でリンクが張られている  
https://github.com/NLxAROSA/CREST  
Project CarsのC++のシェアードメモリサンプルとして利用できるローカルweb APIサーバ  
masterでは値の取得ができなかったが、1.0ブランチからなら取得できた。  

そのままではビルドできないので  
http://www.zlib.net  
からコンパイル済みのlibを取得する。  

1.0ブランチでは
プラットフォームツールセットがVS2013になっているのでVS2015にする。  
パスが通っていないのでincludeとlibへのパスを通す  

実行すると以下のような結果が得られる。  
https://cars-rest-api.com/files/json.txt
