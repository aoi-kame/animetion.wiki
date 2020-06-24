node, yarnはインストール済み。

npm install -g @vue/cli

vueコマンドを使えるようになったか確認する。

vue create my-app

defaultを選択

プロジェクトに移動して、yarn serve

localhost:8080にアクセスし、初期画面が表示されることを確認する。


### Elementのインストール

vue add element

Fully importを選択

ElementUI用のSCSS変数を上書きするかどうか確認されるのでyとする。

矢印で下にいき、jaを選択

yarn serveで初期画面に「el-button」が表示されていたらインストール完了。


### Lottieのインストール

yarn add vue-lottie

