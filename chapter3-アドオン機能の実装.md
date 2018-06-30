### 機能要件		
Chapter2で作成したActionインターフェースの実装クラス群をJarファイルに圧縮し、所定のフォルダに配置する。<BR>
WebサーバーアプリケーションはJarファイル内のActionインターフェースの実装クラスをシステムクラスローダでロードし、動的にインスタンスを生成しexecuteメソッドを実行する。<BR>			
また、所定のフォルダに配置したJarファイルのクラスとリクエストURLの紐づきは拡張性を考慮しプロパティファイルに定義すること。			
			
			
### 使用するJavaAPI
* java.net.URLClassLoader	
* java.util.ResourceBundle
