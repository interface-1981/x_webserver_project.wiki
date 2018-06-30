### 機能要件			
Webブラウザから下記のURLにアクセスした場合に、サーバーマシンのD:/Documentフォルダ以下の[任意のファイル名]に一致するファイルを送信する。<BR>			
http\://サーバーアドレス/[任意のファイル名]			

### 起動方法			
batファイルの実行でWebサーバーアプリケーションを起動する			
			
### 使用するJava API	
* java.net.ServerSocket		
* java.net.Socket		
* java.io.InputStream		
* java.io.OutputStream		

### ソケットAPIによる通信フロー
![ソケット通信](https://github.com/interface-1981/x_webserver_project/blob/master/%E8%B3%87%E6%96%99/image/socket_sequence.png)