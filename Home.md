## Japanese Consumption Tax Extension For Magento2

Japanese Consumption Tax Extension For Magento2は日本のインボイス制度に対応したMagento エクステンションです。


***

## 税額等の計算順序概要
### 税抜
1. 税別毎の代金合計を算出
* 8％商品合計額
* 10%商品合計額
2. 送料の計算
* 送料は10%の商品合計額に加算
3. 各合計から割引額を減算
* カートルール、カタログルールなど
4. 税別毎の税額の計算（税抜合計金額に0.08 0.10をかけた数字が税額）
* 8％税抜商品合計額から8%税額を算出
* 10％税抜商品合計額から10%税額を算出
5. 税額の端数処理（初期値は切り捨て）
* ユーザー指定の方法で、税別毎の合計金額の端数計算
* ユーザー指定の方法で、 各税額の端数計算
6. 税別請求額の計算
* 税別毎の合計額、および税別額の税額を算出
* 請求書作成（適格請求書）

### 税込
1. 税別毎の代金合計を算出​
* 8%商品合計額​
* 10%商品合計額​
2. 送料の計算​
* 送料は10%の合計額に加算​
3. 各合計額から割引額を減算​
* カートルール、カタログルールなど
4. 税別毎の税額の計算（税込合計金額に8/108 10/110をかけた数字が税額）​
* 8％税込商品合計額から8%tax額を算出
* 10％税込商品合計額から10%tax額を算出​
5. 税額の端数処理（初期値は切り捨て）​
* ユーザーが指定した方法で端数計算​​
6. すでに出ている税込金額と端数処理した税額を用いて請求書作成（適格請求書）

### [FAQ](https://github.com/magento/magento-japan-tax/wiki#:~:text=Home-,FAQ,-%E7%A8%8E%E9%A1%8D%E3%81%AE%E8%A8%88%E7%AE%97)

### [History](https://github.com/magento/magento-japan-tax/wiki#:~:text=FAQ-,History,-Install)

### [Version](https://github.com/magento/magento-japan-tax/wiki#:~:text=History-,Install,-Add%20a%20custom)