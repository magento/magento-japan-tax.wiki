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
### カート内インボイス対応の計算
1. ストア＞セールス＞税＞デフォルトの税計算対象地域 は「日本」に設定

### 注文・請求書・クレジットメモの取引メールに登録番号を追加
1. 「マーケティング」->「メールテンプレート」->「新規テンプレートを追加」をクリック
2. 「テンプレート」ドロップダウンメニューから、「Magentoj_JapaneseConsumptionTax」の「フッター」を選択
3.  「テンプレートを読み込む」をクリック
4.  テンプレート名（i.e., JCTフッター）を付けて、「テンプレートを保存」をクリック
5.  「コンテンツ」->「設定」-> 該当ストアの「編集」をクリック
6.  「取引メール」->「フッターテンプレート」のドロップダウンメニューから、4. で作成したテンプレートを選択



