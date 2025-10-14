## Get Access Token
Link: https://auth.mercadolivre.com.br/authorization?response_type=code&client_id=2424830608197308&redirect_uri=https://podean.com/


## Tabelas
### MELI_MASTER
This table contains all Mercado Libre clients.  
It is populated by the **MeliNewClient** Lambda.    
It is queried by the **MeliStartWorkflow** Lambda process to start the individual workflow for each client.     
API: https://api.mercadolibre.com/users/me  
API Doc: https://developers.mercadolivre.com.br/pt_br/consulta-de-usuarios

| Column Name     | Description                                                                     | API Field |
|-----------------|---------------------------------------------------------------------------------|-----------|
| ID              | Internal Podean ID.                                                             | None      |
| ACCOUNT         | Account name, **retrieved from the API**.                                       | nickname  |
| DB              | Database name, **defined by Podean**                                            | None      |
| MARKETPLACE_ID  | Marketplace country, **defined by Podean**.                                     | None      |
| MARKETPLACE     | Marketplace code, depends on the country, **retrieved from the API**.           | site_id   |
| MTYPE           | VC or SC, **defined by Podean**.                                                | None      |
| MELI_ID         | MELI identifier, **retrieved from the API**.                                    | id        |
| ACTIVE          | True = active; False = inactive, **defined by Podean**.                         | None      |
| PADS            | True = has it; False = doesn’t have it, **defined by Podean**.                  | None      |
| BADS            | True = has it; False = doesn’t have it, **defined by Podean**.                  | None      |
| DSP             | True = has it; False = doesn’t have it, **defined by Podean**.                  | None      |
| ACCESS_TOKEN    | Token generated to perform API calls, valid for 6 hours.                        | None      |
| REFRESH_TOKEN   | Token used to obtain a new access token, valid until the next one is generated. | None      |
| CREATION_DATE   | Date when the record was created.                                               | None      |
| LAST_UPDATE     | Date of the last update to this record through Lambda executions.               | None      |

### MELI_ADVERTISING_MASTER
| Column Name      | Description|
|------------------|------------|
| ID               | Advertiser id interno da Podean         |
| MELI_MASTER_ID   |            |
| PRODUCT_ID       | 'BADS', 'PADS', 'DSP' (ou o que a API retornar) |
| ADVERTISER_ID    |            |
| SITE_ID          |            |
| ADVERTISER_NAME  |            |
| ACCOUNT_NAME     |            |
| ACTIVE           |            |
| CREATION_DATE    |            |
| LAST_UPDATE      |            |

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