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

### Endpoint: /v1/cargo/id/{cargo_id}/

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