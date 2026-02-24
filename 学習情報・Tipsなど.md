### Git
ソースコードの管理。  
詳しくは適当にググって欲しい。  
運用としては、mainブランチを大元のソースコードとする。  
そこから、自分でいま開発する機能のためのブランチを新たに作る。  
ある程度機能ができた！と思ったらマージリクエストを出す。  
二人で確認して、それをmainブランチに入れる。  
コマンド的に使用するのは以下。(GUIでもできるはず。Jinsがコマンドライン派なだけ）
* git branch
* git checkout
* git status
* git add
* git commit -m "****"
* git push origin xxxxx

### Kotlin
Android開発のためのプログラミング言語。  
Jinsもあまり詳しくない。  

### Android Studio
ここのサンプルアプリを動かしてみる  
https://akira-watson.com/android/helloworld.html

### Jetpack Compose
AndroidアプリのUIを実装する方法のひとつ。  
方法はいろいろあるけど、Composeを使ってUIを実装したい。  
とりあえずここのチュートリアルが必須  
https://developer.android.com/develop/ui/compose/tutorial?hl=ja