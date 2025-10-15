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
Cadastro dos itens em anuncios. 
API Call:   
`https://api.mercadolibre.com/items?ids=<item id 1, item id 2>&attributes=site_id,id,title,seller_id,category_id,price,status,pictures,attributes,family_id,user_product_id,inventory_id,initial_quantity,available_quantity,sold_quantity,date_created,last_updated,shipping.logistic_type`    
API DOC: https://developers.mercadolivre.com.br/pt_br/itens-e-buscas
| Column Name               | Description | API Field |
|---------------------------|-------------|-----------|
| ID                        | id do item  no mercado livre| body.id |
| UNIVERSAL_CODE            | codigo de identificação universal do item | `attributes.value_name` quando `attributes.id in (GTIN,EAN,UPC)`|
| FAMILY_ID                 |  | body.family_id |
| USER_PRODUCT_ID           |  produto físico que um vendedor possui e oferta através da plataforma | body.user_product_id |
| INVENTORY_ID              | | body.inventory_id |
| TITLE                     | | body.title |
| STATUS                    | | body.status |
| SITE_ID                   | | body.site_id |
| SELLER_ID                 | | body.seller_id |
| CATEGORY_ID               | | body.category_id |
| BRAND                     | | `attributes.value_name` quando `attributes.id = BRAND`|
| PRICE                     | | body.price |
| IMAGE_COUNT               | | count de `body.pictures` |
| INITIAL_QUANTITY          | | body.initial_quantity |
| AVAILABLE_QUANTITY        | São as unidades disponíveis dentro de cada anúncio | available_quantity |
| SOLD_QUANTITY             | | body.sold_quantity |
| SHIPPING_LOGISTIC_TYPE    | | `shipping.logistic_type` |
| ITEM_DATE_CREATED         | | body.date_created |
| ITEM_LAST_UPDATED         | | body.last_updated |