

# Orgão

### POST /v1/orgao/
Adiciona um orgão

Headers:
> Authorization token

Payload:
```Javascript
{
    "o_cod_id": 2456,
    "orgao": "Olinda, PE",
}
```

Response:
```Javascript
{
    "success": true,
    "data": {
        "GovAPI": {
	    "oid": "{oid}"
	}
    }
}
```

Retorno:
> 201 | 400 | 406

# Entidade

### POST /v1/entidade/
Adiciona um orgão

Headers:
> Authorization token

Payload:
```Javascript
{
    "oid": "{oid}",
    "o_e_cod_id": 2456,
    "orgao_entidade_tipo": 1,
    "cnpj": "12345678910123",
    "fantasia": "Nome fantasia",
    "razao_social": "Razao Social",
    "data_fundacao": "YYYY-mm-dd"
}
```

Response:
```Javascript
{
    "success": true,
    "data": {
	"GovAPI": {
	    "oeid": "{oeid}"
	}
    }
}
```

Retorno:
> 201 | 400 | 406


### PUT /v1/orgao/{oeid}/
Altera uma entidade

Headers:
> Authorization token

Payload:
```Javascript
{
    "cnpj": "12345678910123",
    "fantasia": "Nome fantasia",
    "razao_social": "Razao Social",
    "data_fundacao": "YYYY-mm-dd"
}
```

Retorno:
> 200 | 400 | 406