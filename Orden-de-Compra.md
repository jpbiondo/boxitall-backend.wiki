## Crear OrdenCompra
Crea una orden de compra según los parámetros en el body.
- **Request:** POST `/orden-compra`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| orden_cod | intenger | ID de la OC | true |
| fecha | date | Fecha de inicio de la OC | true |
### _Example Request_
```json
//IDK
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| orden_cod | intenger | ID de la OC | 
### _Example Response_
```json
{
 "orden_cod": 1
}
```

## Obtener OrdenCompra
Obtiene todas las ordenes de compra. La respuesta depende del parámetro `view`.
- **Request:** GET `/orden-compra?view={["short"|"full"]}`

### Response Parameters
| Parameter | Type | Description | {view} |
| ---------- | --------- | --------- | --------- | 
| orden_cod | intenger | ID de la orden de compra| "short" \| "long"|
### _Example Response_
```json
{
 "orden_cod": 1
}
```

## Actualizar OrdenCompra
Actualiza la orden de compra especificado con los parámetros cambiados en el body.
- **Request:** PATCH `/orden-compra/{art_cod}`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| orden_cod  | intenger | ID de la orden de compra | false |
### _Example Request_
```json
//IDK
```
### Response Parameters
| Parameter | Type | Description | {view} |
| ---------- | --------- | --------- | --------- | 
| orden_cod | intenger | ID de la orden de compra| "short" \| "long"|
### _Example Response_
```json
{
 "orden_cod": 1
}
```

### Eliminar OrdenCompra
Elimina la orden de comrpa especificado en el código
- **Request:** DELETE `/orden-compra/{orden_cod}`
### Response Parameters
| Parameter | Type | Description | {view} |
| ---------- | --------- | --------- | --------- | 
| orden_cod | intenger | ID de la orden de compra| "short" \| "long"|
### _Example Response_
```json
{
 "orden_cod": 1
}
```