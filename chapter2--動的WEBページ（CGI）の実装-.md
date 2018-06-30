### 機能要件				
Webブラウザから下記のURLにアクセスした場合に、サーバーマシンの[任意のクラス名]に一致するクラスをインスタンス化しexecuteメソッドを実行する。<BR>			
executeメソッドはActionインターフェースに定義し、[任意のクラス名]のクラスはすべてActionインターフェースを実装（implements）すること。<BR>

* URL<BR>
　http\://サーバーアドレス/[任意のクラス名]?パラメータ=値&パラメータ=値…<BR>

* Actionインターフェースのメソッド<BR>		
　public String execute(Map requestParameter, OutputStream response)<BR><BR>
　URLの?以降のパラメータをMap型に変換し、executeメソッドの引数に渡す。<BR>
　executeメソッドの引数のOutputStream 経由でクライアントへレスポンスデータを送信する。			
			
				
### 使用するJava API
* java.lang.Class