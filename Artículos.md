## Crear Articulo
Crea un artículo según los parámetros en el body.
- **Request:** POST `/articulo`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| art_cod | intenger | ID del artículo | true |
| nombre | string| Nombre del artículo | true |
| descripción | string | Descripción del artículo | true |
### _Example Request_
```json
//IDK
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| art_cod | intenger | ID del artículo | 
| nombre | string | Nombre del artículo |
### _Example Response_
```json
{
 "art_cod": 1, 
 "name": "Articulo 12"
}
```

## Obtener Articulos
Obtiene todos los artículos. La respuesta depende del parámetro `view`.
- **Request:** GET `/articulo?view={["short"|"full"]}`

### Response Parameters
| Parameter | Type | Description | {view} |
| ---------- | --------- | --------- | --------- | 
| art_cod | intenger | ID del artículo | "short" \| "long"|
| nombre | string | Nombre del artículo | "short" \| "long"|
### _Example Response_
```json
{
 "art_cod": 1, 
 "name": "Articulo 12"
}
```

## Actualizar Articulo
Actualiza el artículo especificado con los parámetros cambiados en el body.
- **Request:** PATCH `/articulo/{art_cod}`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| art_cod | intenger | ID del artículo | false |
| nombre | string| Nombre del artículo | false |
| descripción | string | Descripción del artículo | false |
### _Example Request_
```json
//IDK
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| art_cod | intenger | ID del artículo | 
| nombre | string | Nombre del artículo |
### _Example Response_
```json
{
 "art_cod": 1, 
 "name": "Articulo 12"
}
```

### Eliminar Articulo
Elimina el artículo especificado en el código
- **Request:** DELETE `/articulo/{art_cod}`
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| art_cod | intenger | ID del artículo | 
| nombre | string | Nombre del artículo |
### _Example Response_
```json
{
 "art_cod": 1, 
 "name": "Articulo 12"
}
```



 
 



 
 



 
 