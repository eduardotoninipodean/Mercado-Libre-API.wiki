## Tables
### MELI_MASTER
This table contains all Mercado Libre clients.  
It is populated by the **MeliNewClient** Lambda.    
It is queried by the **MeliStartWorkflow** Lambda process to start the individual workflow for each client.     
API CALL: `https://api.mercadolibre.com/users/me`    
API Doc: https://developers.mercadolivre.com.br/pt_br/consulta-de-usuarios

| Column Name     | Description                                                                     | API Field |
|-----------------|---------------------------------------------------------------------------------|-----------|
| ID              | Internal Podean ID.                                                             | None      |
| ACCOUNT         | Account name.                                                                   | nickname  |
| DB              | Database name                                                                   | None      |
| MARKETPLACE_ID  | Marketplace country.                                                            | None      |
| MARKETPLACE     | Marketplace code, depends on the country.                                       | site_id   |
| MTYPE           | VC(1p) or SC(3p).                                                               | None      |
| MELI_ID         | MELI identifier.                                                                | id        |
| ACTIVE          | True = active; False = inactive.                                                | None      |
| PADS            | True = has it; False = doesn’t have it.                                         | None      |
| BADS            | True = has it; False = doesn’t have it.                                         | None      |
| DSP             | True = has it; False = doesn’t have it.                                         | None      |
| ACCESS_TOKEN    | Token generated to perform API calls, valid for 6 hours.                        | None      |
| REFRESH_TOKEN   | Token used to obtain a new access token, valid until the next one is generated. | None      |
| CREATION_DATE   | Date when the record was created.                                               | None      |
| LAST_UPDATE     | Date of the last update to this record through Lambda executions.               | None      |

### MELI_ADVERTISING_MASTER
Contains the advertiser accounts of clients registered in **MELI_MASTER**, only if PADS, BADS, or DSP is set to True.   
A client can have more than one advertiser account.    
It is populated by the **MeliGetAdsAccounts** Lambda.   
API BADS CALL: `https://api.mercadolibre.com/advertising/advertisers?product_id=BADS`  
API PADS CALL: `https://api.mercadolibre.com/advertising/advertisers?product_id=PADS`   
API DSP CALL: `https://api.mercadolibre.com/advertising/advertisers?product_id=DISPLAY`     
API BADS DOCS: https://developers.mercadolivre.com.br/pt_br/ads-brand-ads    
API PADS DOCS: https://developers.mercadolivre.com.br/pt_br/product-ads-leitura    
API DSP DOCS: https://developers.mercadolivre.com.br/pt_br/display-ads

| Column Name     | Description                                                      | API Field        |
|-----------------|------------------------------------------------------------------|------------------|
| ID              | Internal Podean ID.                                              | None             |
| MELI_MASTER_ID  | Client `ID` in **MELI_MASTER**.                                  | None             |
| PRODUCT_ID      | Type of advertising product: 'BADS', 'PADS', or 'DSP'.           | None             |
| ADVERTISER_ID   | Advertising account ID.                                          | advertisers.advertiser_id    |
| SITE_ID         | Marketplace code, depends on the country.                        | advertisers.site_id          |
| ADVERTISER_NAME | Advertising account name.                                        | advertisers.advertiser_name  |
| ACCOUNT_NAME    | Store name.                                                      | advertisers.account_name     |
| ACTIVE          | True = active; False = inactive.                                 | None             |
| CREATION_DATE   | Date when the record was created.                                | None             |
| LAST_UPDATE     | Date of the last update to this record through Lambda executions.| None             |


### MELI_ITEMS
Registration of items in listings.    
It is populated by the **MeliGetItems** Lambda.   
API Call:   
`https://api.mercadolibre.com/items?ids=<item id 1, item id 2>&attributes=site_id,id,title,seller_id,category_id,price,status,pictures,attributes,family_id,user_product_id,inventory_id,initial_quantity,available_quantity,sold_quantity,date_created,last_updated,shipping.logistic_type`    
API DOC: https://developers.mercadolivre.com.br/pt_br/itens-e-buscas
| Column Name               | Description                                                                                                  | API Field                             |
|---------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------|
| ID                        | Item ID on Mercado Livre                                                                                     | body.id                                |
| UNIVERSAL_CODE            | Universal product identification code                                                                        | `attributes.value_name` when `attributes.id` in (GTIN, EAN, UPC) |
| FAMILY_ID                 | Identifier used to group all variations of the same product (such as color, size, or model)                  | body.family_id                         |
| USER_PRODUCT_ID           | Internal product identifier defined by the seller                                                            | body.user_product_id                   |
| INVENTORY_ID              | Stock item identifier used for centralized inventory control on Mercado Livre                                | body.inventory_id                      |
| TITLE                     | Product title in the listing                                                                                 | body.title                             |
| STATUS                    | Current status of the listing on Mercado Livre                                                               | body.status                            |
| SITE_ID                   | Country/region code where the item is listed on Mercado Livre                                                | body.site_id                           |
| SELLER_ID                 | Unique identifier of the seller                                                                              | body.seller_id                         |
| CATEGORY_ID               | Product classification in the Mercado Livre catalog (Electronics, Mobile Phones, etc.)                       | body.category_id                       |
| BRAND                     | Product brand                                                                                                | `attributes.value_name` when `attributes.id = BRAND` |
| PRICE                     | Listing price of the item                                                                                    | body.price                             |
| IMAGE_COUNT               | Number of images in the listing                                                                              | count of `body.pictures`               |
| INITIAL_QUANTITY          | Initial quantity available at the time of publication                                                        | body.initial_quantity                  |
| AVAILABLE_QUANTITY        | Current quantity available for sale                                                                          | body.available_quantity                |
| SOLD_QUANTITY             | Total number of units sold                                                                                   | body.sold_quantity                     |
| SHIPPING_LOGISTIC_TYPE    | Shipping logistics type used (e.g. Mercado Envios, Fulfillment, xd_drop_off)                                 | `shipping.logistic_type`               |
| ITEM_DATE_CREATED         | Date when the listing was created                                                                            | body.date_created                      |
| ITEM_LAST_UPDATED         | Date of the last update to the listing                                                                       | body.last_updated                      |


### FACT_ORDERS
Contains sales orders.      
It is populated by the **MeliGetOrders** Lambda.        
API Call: `https://api.mercadolibre.com/orders/search?seller=<Seller_id>&order.date_created.from=2025-07-02T00:00:00.000-04:00&order.date_created.to=2025-07-02T23:59:59.000-04:00&offset=0`        
API DOC: https://developers.mercadolivre.com.br/pt_br/gerenciamento-de-vendas 
| Column Name     | Description                                                                 | API Field            |
|-----------------|-----------------------------------------------------------------------------|----------------------|
| ORDER_ID        | Unique order ID on Mercado Livre                                            | id                   |
| SITE_ID         | Country/region code where the order was created                             | payments.site_id     |
| SELLER_ID       | Unique identifier of the seller                                             | seller.id            |
| BUYER_ID        | Unique identifier of the buyer                                              | buyer.id             |
| STATUS          | Current status of the order (paid, cancelled, shipped, etc.)                | status               |
| DATE_CREATED    | Date and time when the order was created                                    | date_created         |
| DATE_CLOSED     | Date when the order was completed or closed                                 | date_closed          |
| LAST_UPDATED    | Last update timestamp of the order                                          | last_updated         |
| TOTAL_AMOUNT    | Total gross amount of the order                                             | total_amount         |
| PAID_AMOUNT     | Net amount effectively paid by the buyer                                    | paid_amount          |
| CURRENCY_ID     | Currency used in the order (e.g. BRL, USD)                                  | currency_id          |
| FULFILLED       | Indicates whether the order was handled by fulfillment (Full) logistics.    | fulfilled            |
| SHIPPING_ID     | Shipping ID associated with the order                                       | shipping.id          |
| SHIPPING_COST   | Cost of shipping charged                                                    | total_shipping.cost  |
| CREATED_AT      | Timestamp when the record was inserted into the Data Warehouse              | None                 |
| UPDATED_AT      | Timestamp when the record was last updated in the Data Warehouse            | None                 |

### FACT_ORDER_ITEMS
Contains the items of the sales orders.     
It is populated by the **MeliGetOrders** Lambda.
API Call: `https://api.mercadolibre.com/orders/search?seller=<Seller_id>&order.date_created.from=2025-07-02T00:00:00.000-04:00&order.date_created.to=2025-07-02T23:59:59.000-04:00&offset=0`        
API DOC: https://developers.mercadolivre.com.br/pt_br/gerenciamento-de-vendas 
| Column Name       | Description                                                                 | API Field                               |
|-------------------|-----------------------------------------------------------------------------|-----------------------------------------|
| ORDER_ID          | Unique order ID linked to FACT_ORDERS                                       | id                                      |
| ITEM_ID           | Item ID of the product in the order (listing ID on Mercado Livre)           | order_items.item.id                     |
| TITLE             | Product title at the time of purchase                                       | order_items.item.title                  |
| CATEGORY_ID       | Product classification in the Mercado Livre catalog (Electronics, Mobile Phones, etc.) | order_items.item.category_id |
| SELLER_SKU        | Seller-defined SKU for the product                                          | order_items.seller_sku                  |
| ITEM_CONDITION    | Condition of the product (new or used)                                      | order_items.item.condition              |
| QUANTITY          | Quantity purchased                                                          | order_items.quantity                    |
| UNIT_PRICE        | Unit price effectively paid                                                 | order_items.unit_price                  |
| FULL_UNIT_PRICE   | Full unit price before discounts                                            | order_items.full_unit_price             |
| CURRENCY_ID       | Currency used in the order (e.g. BRL, USD)                                  | order_items.currency_id                 |
| CREATED_AT        | Timestamp when the record was inserted into the Data Warehouse              | None                                    |
| UPDATED_AT        | Timestamp when the record was last updated in the Data Warehouse            | None                                    |
