
# Obtendo as lotações

### GET  /v1/lotacao/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "lotacao_id":"{id}",
            "lotacao":"Título da lotação",
            "uupfid": "{snowflake_id}",
            "data_hora": "{%Y-%m-%d}"
         }
      ]
   }
}
```

# Obtendo uma lotação

### GET /v1/lotacao/{lotacao_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":{
         "lotacao_id":"{id}",
         "lotacao":"Título da lotação",
         "uupfid": "{snowflake_id}",
         "data_hora": "{%Y-%m-%d}"
      }
   }
}
```

# Pesquisando as lotações por semelhança

### GET /v1/lotacao/search/{needle}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "lotacao_id":"{id}",
            "lotacao":"Título da lotação",
            "uupfid": "{snowflake_id}",
            "data_hora": "{%Y-%m-%d}"
         }
      ]
   }
}
```

# Inserindo uma lotação

### POST /v1/lotacao/
Insere uma nova lotação para o oid do usuário logado

Payload:
```Javascript
{
	"lotacao": "(nome_lotação)",
}
```

Retorno:
```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI": {
        "lotacao_id":"{id}"
      }
   }
}
```
> 201 | 403 | 406 | 409