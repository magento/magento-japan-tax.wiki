セットアップの方法を解説します。

## システム要件

### 検証済
- Magento 2.4.6
- PHP 8.1

### 未検証
- Magento 2.4.5, 2.4.4,  2.4.3
- PHP 7.4

## インストール

### Composer経由でのインストール

```
composer require magentoj/magento-japan-tax
```

### マニュアルインストール

ソースコードをレポジトリからClone

```
mkdir -p app/code/Magentoj
git clone git@github.com:magento/magento-japan-tax.git app/code/Magentoj/JapaneseConsumptionTax
```

## プラグイン有効化

```
bin/magento module:enable Magentoj_JapaneseConsumptionTax
```

## 設定
### 注文・請求書・クレジットメモの取引メールに登録番号を追加する

「マーケティング」->「メールテンプレート」->「新規テンプレートを追加」をクリック
「テンプレート」ドロップダウンメニューから、「Magentoj_JapaneseConsumptionTax」の「フッター」を選択
「テンプレートを読み込む」をクリック
適当にテンプレート名（i.e., JCTフッター）を付けて、「テンプレートを保存」をクリック
「コンテンツ」->「設定」-> 該当ストアの「編集」をクリック
「取引メール」->「フッターテンプレート」のドロップダウンメニューから、4. で作成したテンプレートを選択
「設定を保存」をクリック
注文、請求書、クレジットメモを作成し、取引メールの最下部にストア住所と登録番号が表示されていることを確認する（以下のスクリーンショットを参照）
```
