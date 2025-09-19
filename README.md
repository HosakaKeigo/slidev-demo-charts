# Slidev Workspace
Slidevを作成するためのリポジトリ。

## 開発方法
### 1. リポジトリをクローンしてローカルで開発
`git clone`して、ローカルで開発します。

### 2. GitHub Codespacesを利用して開発
GitHub Codespacesを利用して、ブラウザ上で開発します。

#### 起動方法
1. GitHubのリポジトリページにアクセスします。
2. 「Code」ボタンをクリックします。
3. 「Codespaces」タブを選択します。
4. 「New codespace」ボタンをクリックします。

## スライドの作成方法
`slides/`以下にmarkdown形式でスライドを作成します。
`theme: ptna`を設定するとピティナのテーマが適用されます。

## スライドの起動方法
`pnpm slidev slides/<slide-name>.md`でスライドを起動します。
