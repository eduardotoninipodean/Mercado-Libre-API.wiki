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
Possui as contas Adivetiser dos clientes cadastrados em **MELI_MASTER**.


| Column Name      | Description| API Field |
|------------------|------------|-----------|
| ID               | Internal Podean ID |
| MELI_MASTER_ID   | Id do Cliente em **MELI_MASTER** |
| PRODUCT_ID       | 'BADS', 'PADS', 'DSP' |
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