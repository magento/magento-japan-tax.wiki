セットアップの方法を解説します。

## システム要件

### 検証済
- Magento 2.4.6
- PHP 8.1

### 未検証
- Magento 2.4.5, 2.4.4,  2.4.3
- PHP 7.4

## インストール

### Composer

```
composer require magentoj/magento-japan-tax
```

プラグイン有効化

```
bin/magento module:enable Magentoj_JapaneseConsumptionTax
```

### マニュアルインストール

ソースコードをレポジトリからClone

```
mkdir -p app/code/Magentoj
git clone git@github.com:magento/magento-japan-tax.git app/code/Magentoj/JapaneseConsumptionTax
```

プラグイン有効化

```
bin/magento module:enable Magentoj_JapaneseConsumptionTax
```