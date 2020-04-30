### POST /v1/orgao-entidade-id/

Consulta órgão e entidades

Header:

> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "orgaos": [
    "{oid1}",
    "{oid2}",
    "{oid3}"
  ],
  "entidades": [
    "{oeid1}",
    "{oeid2}",
    "{oeid3}"
  ]
}
```
Resposta:
```Javascript
{
  "success": true,
  "data": {
    "GovernancaAPI": { 
      "orgaos": [
        {
          "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
          "orgao": "Lagoa do Carro, PE",
          "orgaoCod": 9
        }
      ],
      "entidades": [
        {
          "oeid": "6153eac90d3927f5faa91ebc36adb8",
          "nome": "Prefeitura Municipal de Garanhuns",
          "tipo": "Prefeitura",
          "entidadeCod": 14,
          "pessoa_juridica": {
            "pj_id": "d15b434c048920e4c1ff27c6aeceb6",
            "razao_social": "Prefeitura Municipal de Garanhuns",
            "fantasia": "Prefeitura Municipal de Garanhuns",
            "cnpj": "11303906000100",
            "fundacao": "2000-01-01"
          }
        }
      ]
    }
  }
}
```
Resposta:
> 200 | 403