# Obtendo os cargos

> GET

### Endpoint: /v1/cargo/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "cargo_id":"{id}",
            "cargo":"Título do cargo",
            "cbo": "CBO"
         }
      ]
   }
}
```

# Obtendo um cargo

> GET

### Endpoint: /v1/cargo/{cargo_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":{
         "cargo_id":"{id}",
         "cargo":"Título do cargo",
         "cbo": "CBO"
      }
   }
}
```

# Obtendo cargos vinculados a uma lotação

> GET

### Endpoint: /v1/cargo/lotacao/{lotacao_id}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "cargo_id":"{id}",
            "cargo":"Título do cargo",
            "cbo": "CBO"
         }
      ]
   }
}
```

# Pesquisando os cargos por semelhança

> GET

### Endpoint: /v1/cargo/search/{needle}/

Retorno:

```Javascript
{
   "success":true,
   "data":{
      "GovernancaAPI":[
         {
            "cargo_id":"{id}",
            "cargo":"Título do cargo",
            "cbo": "CBO"
         }
      ]
   }
}
```
