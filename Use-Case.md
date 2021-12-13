# 使用者案例

## Case 1
| 項目       | 敘述                                 |
| ----------------- | ---------------------------------- |
| Use Case Id       | 1                                  |
| Use case name     | 訂購下單                           |
| Description       | 消費者可以透過此平台向商家購買商品 |
| Actors            | 消費者                             |
| Assumption        | 下單失敗                           |
| Constraints       | 必須先註冊會員                     |
| Priority          | High                               |
| Pre-conditions    | 要從購物車勾選自己要購買的東西     |
| Post-conditions   | 下訂成功後，就會產生訂單，反之則無 |
| Basic how         | 1.挑選想要的商品加入購物車         |
|                   | 2.勾選確定要買的商品               |
|                   | 3.按確定購買鍵                     |
|                   | 4.會產生一筆訂單                   |
| Alternative Flows | 無                                 |
| Exceptional Flows | 無                                 |
| Include Use-case  | 收款/撥款                          |
| Business Rules |無                                    |
| Special Rules | 無                                   |
| Artifacts | 無                                   |
| Use Case Glossay | 訂單資訊=商品+訂購人名字+訂購人電話+配送資料+金額 |


## Case 2
| 項目        | 敘述                                  |
| ------------------ | ---------------------------------- |
| Use case id        | 2     | 
| Use case name      | 上架 |
| Description        | 商家要把出售的商品放到平台   | 
| Actors             | 商家  |
| Assumptions        | 價格標錯     | 
| Constraints        | 要是此平台的會員 |
| Priority           | High      | 
| Pre-condition      | 先登入此平台 | 
| Post-condition     | 買家可以看到所上架的商品 | 
| Basic Flow         | 1.輸入商品資訊      | 
|                    | 2.點擊上架      | 
| Alternative Flow   | 無      | 
| Exceptional Flow   | 標錯價格      | 
| Include Use-case   | 無      | 
| Business Rules     | 無      | 
| Special Requirment | 非盜版商品      | 
| Artifacts          | 無      | 
| Use case Glossary  | 上架商品資訊=商品名稱+圖片+價格+數量+簡介      | 