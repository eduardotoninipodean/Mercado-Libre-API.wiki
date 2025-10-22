## Tables
### MELI_MASTER
This table contains all Mercado Libre clients.  
It is populated by the **MeliNewClient** Lambda.    
It is queried by the **MeliStartWorkflow** Lambda process to start the individual workflow for each client.     
API Call: `https://api.mercadolibre.com/users/me`    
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
API Doc: https://developers.mercadolivre.com.br/pt_br/itens-e-buscas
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
It is queried by the **MeliGetOrderShipments** Lambda process to get the SHIPPING_ID.         
API Call: `https://api.mercadolibre.com/orders/search?seller=<Seller_id>&order.date_created.from=2025-07-02T00:00:00.000-04:00&order.date_created.to=2025-07-02T23:59:59.000-04:00&offset=0`        
API Doc: https://developers.mercadolivre.com.br/pt_br/gerenciamento-de-vendas 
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
API Doc: https://developers.mercadolivre.com.br/pt_br/gerenciamento-de-vendas 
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


### MELI_PADS_CAMPAIGNS
Contains product campaigns (PADS).      
It is populated by the **MeliGetAdsCampaignProducts** Lambda.       
API Call: `https://api.mercadolibre.com/advertising/MLB/advertisers/<ADVERTISER_ID>/product_ads/campaigns/search?limit=5&offset=0&date_from=2025-08-01&date_to=2025-10-21`      
API Doc: https://developers.mercadolivre.com.br/pt_br/product-ads-leitura

| Column Name               | Description                                                                                   | API Field                     |
|---------------------------|-----------------------------------------------------------------------------------------------|--------------------------------|
| CAMPAIGN_ID               | Unique identifier of the campaign                                                             | id                             |
| ADVERTISER_ID             | Identifier of the advertiser who owns the campaign                                            | advertiser_id                  |
| SITE_ID                   | Country/region code where the campaign was created (e.g. MLB)                                 | From request context/URL       |
| NAME                      | Campaign name                                                                                 | name                           |
| STATUS                    | Current campaign status (e.g. active, paused, archived)                                       | status                         |
| LAST_UPDATED              | Date of the last update to the campaign                                                       | last_updated                   |
| DATE_CREATED              | Date when the campaign was created                                                            | date_created                   |
| STRATEGY                  | Bidding strategy used in the campaign (e.g. INCREASE, PROFITABILITY)                          | strategy                       |
| ACOS_TARGET               | Target Advertising Cost of Sales (ACOS) for the campaign                                      | acos_target                    |
| ACOS_TOP_SEARCH_TARGET    | Target ACOS for ads placed in top search positions                                            | acos_top_search_target         |
| CHANNEL                   | Advertising channel type                                                                      | channel                        |
| SALESFORCE_EVENT_ID       | ID referencing an associated Salesforce marketing event                                       | salesforce_event_id            |
| BUDGET                    | Total campaign budget                                                                         | budget                         |
| AUTOMATIC_BUDGET          | Indicates if the campaign budget is automatically adjusted                                    | automatic_budget               |
| CREATION_DATE             | Timestamp when the record was inserted into the Data Warehouse                                | None                           |
| LAST_UPDATE               | Timestamp of the last update in the Data Warehouse                                            | None                           |

### MELI_PADS_METRICS_DAILY
Contains the daily metrics of the campaigns from the MELI_PADS_CAMPAIGNS table.     
It is populated by the **MeliGetAdsCampaignProductsMetrics** Lambda.        
API Call: `https://api.mercadolibre.com/advertising/MLB/advertisers/<ADVERTISER_ID>/product_ads/campaigns/search?limit=5&offset=0&date_from=2025-08-01&date_to=2025-10-21&&metrics=clicks,prints,ctr,cost,cpc,acos,organic_units_quantity,organic_units_amount,organic_items_quantity,direct_items_quantity,indirect_items_quantity,advertising_items_quantity,cvr,roas,sov,direct_units_quantity,indirect_units_quantity,units_quantity,direct_amount,indirect_amount,total_amount,impression_share,top_impression_share,lost_impression_share_by_budget,lost_impression_share_by_ad_rank,acos_benchmark`      
API Doc: https://developers.mercadolivre.com.br/pt_br/product-ads-leitura

| Column Name                     | Description                                                                                     | API Field                                   |
|---------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------|
| DATE                            | Date of the metric record (daily granularity)                                                   | date                                        |
| SITE_ID                         | Country/region code (e.g. MLB)                                                                  | From request context/URL                    |
| ADVERTISER_ID                   | Identifier of the advertiser                                                                    | advertiser_id                               |
| CAMPAIGN_ID                     | Identifier of the campaign                                                                      | campaign_id                                 |
| CLICKS                          | Number of ad clicks                                                                             | clicks                                      |
| PRINTS                          | Number of impressions (times the ad was shown)                                                  | prints                                      |
| CTR                             | Click-through rate (clicks ÷ prints)                                                            | ctr                                         |
| COST                            | Total advertising cost                                                                          | cost                                        |
| CPC                             | Average cost per click (cost ÷ clicks)                                                          | cpc                                         |
| ACOS                            | Advertising cost of sales (cost ÷ total attributed sales)                                       | acos                                        |
| ORGANIC_UNITS_QUANTITY          | Number of organic units sold (not from ads)                                                     | organic_units_quantity                      |
| ORGANIC_UNITS_AMOUNT            | Total amount from organic sales                                                                 | organic_units_amount                        |
| ORGANIC_ITEMS_QUANTITY          | Number of unique organic items sold                                                             | organic_items_quantity                      |
| DIRECT_ITEMS_QUANTITY           | Number of unique items sold directly from ads                                                   | direct_items_quantity                       |
| INDIRECT_ITEMS_QUANTITY         | Number of unique items sold indirectly from ads                                                 | indirect_items_quantity                     |
| ADVERTISING_ITEMS_QUANTITY      | Total number of unique items attributed to advertising                                          | advertising_items_quantity                  |
| CVR                             | Conversion rate (orders ÷ clicks)                                                               | cvr                                         |
| ROAS                            | Return on ad spend (revenue ÷ cost)                                                             | roas                                        |
| SOV                             | Share of voice (visibility compared to competitors)                                             | sov                                         |
| DIRECT_UNITS_QUANTITY           | Number of units sold directly from ads                                                          | direct_units_quantity                       |
| INDIRECT_UNITS_QUANTITY         | Number of units sold indirectly from ads                                                        | indirect_units_quantity                     |
| UNITS_QUANTITY                  | Total units sold (direct + indirect + organic)                                                  | units_quantity                              |
| DIRECT_AMOUNT                   | Revenue from direct ad conversions                                                              | direct_amount                               |
| INDIRECT_AMOUNT                 | Revenue from indirect ad conversions                                                            | indirect_amount                             |
| TOTAL_AMOUNT                    | Total revenue attributed to the campaign                                                        | total_amount                                |
| IMPRESSION_SHARE                | Impression share (percentage of impressions received)                                           | impression_share                            |
| TOP_IMPRESSION_SHARE            | Share of impressions in top search positions                                                    | top_impression_share                        |
| LOST_IMPRESSION_SHARE_BY_BUDGET | Impression loss percentage due to insufficient budget                                           | lost_impression_share_by_budget             |
| LOST_IMPRESSION_SHARE_BY_AD_RANK| Impression loss percentage due to low ad relevance or bid                                       | lost_impression_share_by_ad_rank            |
| ACOS_BENCHMARK                  | Benchmark ACOS compared to similar advertisers                                                  | acos_benchmark                              |
| CREATION_DATE                   | Timestamp when the record was inserted into the Data Warehouse                                  | None                                        |
| LAST_UPDATE                     | Timestamp of the last update in the Data Warehouse                                              | None                                        |


### MELI_PADS_ITEM_METRICS_DAILY
Contains the item metrics of the campaigns from the MELI_PADS_METRICS_DAILY table.      
It is populated by the **MeliGetAdsCampaignProductsItemsMetrics** Lambda.       
API Call: `https://api.mercadolibre.com/advertising/advertisers/5419/product_ads/items?limit=50&offset=0&date_from=2025-08-01&date_to=2025-08-30&metrics=clicks,prints,ctr,cost,cpc,acos,organic_units_quantity,organic_units_amount,organic_items_quantity,direct_items_quantity,indirect_items_quantity,advertising_items_quantity,cvr,roas,sov,direct_units_quantity,indirect_units_quantity,units_quantity,direct_amount,indirect_amount,total_amount&metrics_summary=true`     
API Doc: https://developers.mercadolivre.com.br/pt_br/product-ads-leitura

| Column Name                     | Description                                                                                     | API Field                                      |
|---------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------|
| DATE                            | Date of the metric record (daily granularity)                                                   | date                                           |
| SITE_ID                         | Country/region code (e.g. MLB)                                                                  | From request context/URL                       |
| ADVERTISER_ID                   | Identifier of the advertiser                                                                    | advertiser_id                                  |
| CAMPAIGN_ID                     | Identifier of the campaign                                                                      | campaign_id                                    |
| AD_GROUP_ID                     | Identifier of the ad group within the campaign                                                  | ad_group_id                                    |
| ITEM_ID                         | Item ID of the advertised product                                                               | item_id                                        |
| TITLE                           | Title of the product at the time of reporting                                                   | title                                          |
| STATUS                          | Status of the item within the campaign (active, paused, etc.)                                   | status                                         |
| PRICE                           | Current price of the item                                                                       | price                                          |
| CHANNEL                         | Advertising channel type (e.g. search, display)                                                 | channel                                        |
| LISTING_TYPE_ID                 | Listing type (e.g. gold_pro, gold_special)                                                      | listing_type_id                                |
| DOMAIN_ID                       | Product domain or category grouping                                                             | domain_id                                      |
| CLICKS                          | Number of ad clicks                                                                             | clicks                                         |
| PRINTS                          | Number of impressions                                                                           | prints                                         |
| CTR                             | Click-through rate (clicks ÷ prints)                                                            | ctr                                            |
| COST                            | Total advertising cost                                                                          | cost                                           |
| CPC                             | Average cost per click                                                                          | cpc                                            |
| ACOS                            | Advertising cost of sales                                                                       | acos                                           |
| DIRECT_AMOUNT                   | Revenue from direct ad conversions                                                              | direct_amount                                  |
| INDIRECT_AMOUNT                 | Revenue from indirect ad conversions                                                            | indirect_amount                                |
| TOTAL_AMOUNT                    | Total revenue attributed to the item                                                            | total_amount                                   |
| DIRECT_UNITS_QUANTITY           | Units sold from direct ad interactions                                                          | direct_units_quantity                          |
| INDIRECT_UNITS_QUANTITY         | Units sold through indirect ad influence                                                        | indirect_units_quantity                        |
| UNITS_QUANTITY                  | Total units sold (direct + indirect + organic)                                                  | units_quantity                                 |
| DIRECT_ITEMS_QUANTITY           | Number of unique items sold directly through ads                                                | direct_items_quantity                          |
| INDIRECT_ITEMS_QUANTITY         | Number of unique items sold indirectly through ads                                              | indirect_items_quantity                        |
| ADVERTISING_ITEMS_QUANTITY      | Total number of items attributed to advertising                                                 | advertising_items_quantity                     |
| ORGANIC_UNITS_QUANTITY          | Number of organic units sold                                                                    | organic_units_quantity                         |
| ORGANIC_UNITS_AMOUNT            | Total amount from organic sales                                                                 | organic_units_amount                           |
| ORGANIC_ITEMS_QUANTITY          | Number of unique items sold organically                                                         | organic_items_quantity                         |
| CVR                             | Conversion rate (orders ÷ clicks)                                                               | cvr                                            |
| ROAS                            | Return on ad spend (revenue ÷ cost)                                                             | roas                                           |
| SOV                             | Share of voice (visibility share vs competitors)                                                | sov                                            |
| CREATION_DATE                   | Timestamp when the record was inserted into the Data Warehouse                                  | None                                           |
| LAST_UPDATE                     | Timestamp of the last update in the Data Warehouse                                              | None                                           |

### FACT_CLAIMS
Contains claims (disputes) opened in Mercado Livre, including resolution details and related order references. Contain the Returns.     
It is populated by the **MeliGetClaims** Lambda.       
API Call: `https://api.mercadolibre.com/post-purchase/v1/claims/search?site_id=<SITE_ID>&range=last_updated:after:2024-09-18T00:00:00.000-04:00,before:2025-09-18T23:59:59.000-04:00&sort:des`        
API Doc: https://developers.mercadolibre.com.ar/en_us/working-with-claims
| Column Name                | Description                                                                                   | API Field                                      |
|----------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------|
| CLAIM_ID                   | Unique ID of the claim                                                                        | id                                             |
| RESOURCE                   | Type of resource associated with the claim (e.g. order)                                      | resource                                       |
| RESOURCE_ID                | ID of the related resource (links to order ID)                                               | resource_id                                    |
| STATUS                     | Current status of the claim (e.g. closed, open)                                              | status                                         |
| TYPE                       | Claim type (e.g. mediations, cancellations, returns)                                         | type                                           |
| STAGE                      | Current stage of the claim process (e.g. dispute, chargeback)                                | stage                                          |
| PARENT_ID                  | Parent claim ID, if applicable                                                               | parent_id                                      |
| REASON_ID                  | Code identifying the reason for the claim                                                    | reason.id or reason_id                         |
| FULFILLED                  | Indicates whether the order associated with the claim was fulfilled                          | derived field                                  |
| QUANTITY_TYPE              | Type of quantity associated with the claim (e.g. total)                                      | quantity_type                                  |
| SITE_ID                    | Country/region code where the claim was created                                              | site_id                                        |
| RESOLUTION_REASON          | Resolution reason provided for the claim                                                     | resolution.reason                              |
| RESOLUTION_DATE_CREATED    | Date when the claim resolution process started                                               | resolution.date_created                        |
| RESOLUTION_CLOSED_BY       | Entity that closed the claim (e.g. mediator, seller)                                         | resolution.closed_by                           |
| RESOLUTION_APPLIED_COVERAGE| Indicates whether coverage (e.g. Buyer Protection Program) was applied                       | resolution.applied_coverage                    |
| CLAIM_DATE_CREATED         | Date when the claim was created                                                              | date_created                                   |
| CLAIM_LAST_UPDATED         | Date of the last update on the claim                                                         | last_updated                                   |
| CREATED_AT                 | Timestamp when the record was inserted into the Data Warehouse                               | None                                           |
| UPDATED_AT                 | Timestamp of the last update in the Data Warehouse                                           | None                                           |

### FACT_SHIPMENTS
Contains shipping data from Mercado Livre, including shipment status history and logistics details.     
It is populated by the **MeliGetOrderShipments** Lambda.       
Api Call: `https://api.mercadolibre.com/shipments/<SHIPPING_ID>`        
API Doc: https://developers.mercadolibre.com.ar/en_us/mercadoenvios-1

| Column Name                          | Description                                                                                     | API Field                                         |
|--------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| SHIPMENT_ID                          | Unique identifier of the shipment                                                              | id                                               |
| ORDER_ID                             | Associated order ID                                                                             | order_id                                         |
| SERVICE_ID                           | Shipping service identifier used for the shipment                                              | service_id                                       |
| SENDER_ID                            | ID of the sender (usually the seller)                                                          | sender.id                                        |
| RECEIVER_ID                          | ID of the receiver (buyer)                                                                     | receiver.id                                      |
| SITE_ID                              | Country/region code where the shipment was created                                             | site_id                                          |
| STATUS                               | Current status of the shipment (e.g. shipped, delivered, returned)                             | status                                           |
| LOGISTIC_TYPE                        | Type of logistics used (e.g. drop_off, xd_drop_off, cross_docking, fulfillment)               | logistic_type                                    |
| SUBSTATUS                            | Additional details of the shipment status                                                      | substatus                                        |
| TYPE                                 | Shipment type (e.g. default, self_service)                                                     | type                                             |
| MODE                                 | Shipping mode used (e.g. me1, me2 for Mercado Envios)                                         | mode                                             |
| TRACKING_METHOD                      | Tracking provider or method used for shipment tracking                                        | tracking_method                                  |
| TRACKING_NUMBER                      | Tracking number associated with the shipment                                                   | tracking_number                                  |
| ORDER_COST                           | Shipping cost paid by the buyer                                                                | order_cost                                       |
| BASE_COST                            | Base shipping cost before adjustments                                                          | base_cost                                        |
| STATUS_HIST_DATE_SHIPPED             | Date the shipment was marked as shipped                                                        | status_history.date_shipped                      |
| STATUS_HIST_DATE_RETURNED            | Date the shipment was marked as returned                                                       | status_history.date_returned                     |
| STATUS_HIST_DATE_DELIVERED           | Date the shipment was marked as delivered                                                      | status_history.date_delivered                    |
| STATUS_HIST_DATE_FIRST_VISIT         | Date of the first delivery attempt                                                             | status_history.date_first_visit                  |
| STATUS_HIST_DATE_NOT_DELIVERED       | Date when the delivery attempt failed                                                          | status_history.date_not_delivered                |
| STATUS_HIST_DATE_CANCELLED           | Date the shipment was cancelled                                                                | status_history.date_cancelled                    |
| STATUS_HIST_DATE_HANDLING            | Date when the shipment entered handling phase                                                  | status_history.date_handling                     |
| STATUS_HIST_DATE_READY_TO_SHIP       | Date when the shipment was ready to be shipped                                                 | status_history.date_ready_to_ship                |
| SHIPMENT_LAST_UPDATED                | Last time the shipment information was updated                                                 | last_updated                                     |
| SHIPMENT_DATE_CREATED                | Date the shipment record was created                                                           | date_created                                     |
| CREATED_AT                           | Timestamp when the record was inserted into the Data Warehouse                                 | DW metadata                                      |
| UPDATED_AT                           | Timestamp of the last update in the Data Warehouse                                             | DW metadata                                      |
