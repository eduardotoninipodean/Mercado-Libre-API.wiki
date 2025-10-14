## Tables
### MELI_MASTER
This table contains all Mercado Libre clients.  
It is populated by the **MeliNewClient** Lambda.    
It is queried by the **MeliStartWorkflow** Lambda process to start the individual workflow for each client.     
API: https://api.mercadolibre.com/users/me  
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
It is populated by the **MeliGetAdsAccounts** Lambda.   
API BADS: https://api.mercadolibre.com/advertising/advertisers?product_id=BADS  
API PADS: https://api.mercadolibre.com/advertising/advertisers?product_id=PADS  
API DSP: https://api.mercadolibre.com/advertising/advertisers?product_id=DISPLAY    
API BADS DOCS: https://developers.mercadolivre.com.br/pt_br/ads-brand-ads    
API PADS DOCS: https://developers.mercadolivre.com.br/pt_br/product-ads-leitura    
API DSP DPCS: https://developers.mercadolivre.com.br/pt_br/display-ads

| Column Name     | Description                                                      | API Field        |
|-----------------|------------------------------------------------------------------|------------------|
| ID              | Internal Podean ID.                                              | None             |
| MELI_MASTER_ID  | Client ID in **MELI_MASTER**.                                    | None             |
| PRODUCT_ID      | Type of advertising product: 'BADS', 'PADS', or 'DSP'.           | None             |
| ADVERTISER_ID   | Advertising account ID.                                          | advertiser_id    |
| SITE_ID         | Marketplace code, depends on the country.                        | site_id          |
| ADVERTISER_NAME | Advertising account name.                                        | advertiser_name  |
| ACCOUNT_NAME    | Store name.                                                      | account_name     |
| ACTIVE          | True = active; False = inactive.                                 | None             |
| CREATION_DATE   | Date when the record was created.                                | None             |
| LAST_UPDATE     | Date of the last update to this record through Lambda executions.| None             |


### MELI_ITEMS
Cadastro dos itens em anuncios
| Column Name               | Description                                                                 |
|---------------------------|---------------------------------------------------------------------------|
| ID                        | |
| UNIVERSAL_CODE            | |
| FAMILY_ID                 | |
| USER_PRODUCT_ID           | |
| INVENTORY_ID              | |
| TITLE                     | |
| STATUS                    | |
| SITE_ID                   | |
| SELLER_ID                 | |
| CATEGORY_ID               | |
| BRAND                     | |
| PRICE                     | |
| IMAGE_COUNT               | |
| INITIAL_QUANTITY          | |
| AVAILABLE_QUANTITY        | São as unidades disponíveis dentro de cada anúncio                        |
| SOLD_QUANTITY             | |
| SHIPPING_LOGISTIC_TYPE    | |
| ITEM_DATE_CREATED         | |
| ITEM_LAST_UPDATED         | |