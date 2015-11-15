# EMRの立ち上げ方

## ステップ１
* AWSログイン: https://cspiral2015.signin.aws.amazon.com/console
* トップページ: 分析の EMR をクリック ->「クラスターを作成」をクリック

### クラスターの作成
1. 「詳細オプションに移動する」をクリックする．
2. 「クラスター名」: 「cs2015c4_emr」or 「cs2015c4_emr_xxxx」(xxxxは任意の文字列)を入力する
3. 「タグ」: ["Name", "cs2015c4_emr"], ["Owner", "cs2015c4"], ["Type", "emr"]を入力する
4. 「ソフトウェア設定」: 「バージョン」を「2.4.11」を選択
5. 「インストールするアプリケーション」: Hadoop以外を削除する（×ボタンを押す）
6. 「ハードウェア構成」: 「マスター」: c1.medium カウントを1にする，「コア」: c1.medium カウントを1にする．
7. 「セキュリティとアクセス」 : cs2015c4_key を選択する．
8. 最後に画面右下の「クラスターを作成」をクリックする．

### クラスターの起動
1. クラスターの状態が待機中になればOK（暫く、開始中状態になっているはずです．）
2. マスターパブリックDNS名をメモしておこう．

## ステップ２
### SoftEther VPN クライアント接続の設定をする
* 「接続名」: ritzvpn
* 「ホスト名」: 54.65.154.15
* 「仮想HUB名」: VPN
* 「ユーザ名」: vpn
* 「パスワード」: *******

を項目に入力して「OK」をクリックする．

## ステップ３
### build.xmlの編集
1. build-common.xml: `<property name="ssh.server" value="立ち上げたEMRのDNS名"/>`
2. build-common.xml: `<property name="ssh.key" value="C:/pbl/ssh_key/cs2015c4_key.pem">`
3. build.xml: `<target name="run.実行MRクラス名">`
4. build.xml: `<sshexec .. command="hadoop jar main.jar posmining.example.実行MRクラス名 s3://cspiral-bigdata/posdata/">`

## ステップ４
1. build.xml を右クリック -> 「実行」-> 「Ant ビルド(2)」をクリック
2. 実行する　ターゲットにチェックして「実行」をクリック

## ステップ５
1. 「http://DNS名:9100」にアクセスすると実行過程を確認出来る

## ステップ６
### 入力データを確認する
1. トップページ -> 「ストレージ & コンテンツ配信」-> S3のアイコンをクリック

### 結果を取得する
1. 「http://DNS名:9101」にアクセス
2. Browse the filesystemのリンクから /user/hadoop/out/ からダウンロードする．


