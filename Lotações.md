# Obtendo as lotações

> GET

### Endpoint: /v1/lotacao/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "lotacao_id":"{id}",
            "lotacao":"Título da lotação"
         }
      ]
   }
}
```

# Obtendo uma lotação

> GET

### Endpoint: /v1/lotacao/{lotacao_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":{
         "lotacao_id":"{id}",
         "lotacao":"Título da lotação"
      }
   }
}
```

# Pesquisando as lotações por semelhança

> GET

### Endpoint: /v1/lotacao/search/{needle}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "lotacao_id":"{id}",
            "lotacao":"Título da lotação"
         }
      ]
   }
}
```
