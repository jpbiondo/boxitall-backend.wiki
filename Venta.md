## Crear Venta
Crea una venta según los parámetros en el body.
- **Request:** POST `/venta`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| venta_cod | intenger | ID de la venta | true |
| fecha | date | Fecha donde se hizo la venta | true |
### _Example Request_
```json
//IDK
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| venta_cod | intenger | ID de la venta | 
### _Example Response_
```json
{
 "venta_cod": 1
}
```

## Obtener Venta
Obtener todas las ventas.
- **Request:** GET `/venta`
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| venta_cod | intenger | ID de la venta | 
### _Example Response_
```json
{
 "venta_cod": 1
}
```

## Eliminar venta [DEBUG]
Elimina venta según id
- **Request:** DELETE `/venta/{venta_cod}`
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| venta_cod | intenger | ID de la venta | 
### _Example Response_
```json
{
 "venta_cod": 1
}
```


