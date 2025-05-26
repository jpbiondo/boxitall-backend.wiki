## Crear EstadoOrdenCompra
Crea un estado de orden de compra según los parámetros en el body.
- **Request:** POST `/estado-orden-compra`
### Request Form Data
| Parameter | Type | Description | Required
| ---------- | --------- | --------- | --------- |
| eoc_cod | intenger | ID del estado | true |
| nombre | string | Nombre del estado | true |
### _Example Request_
```json
{
 "eoc_cod": 1,
 "nombre": "Cancelado"
}
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| eoc_cod | intenger | ID del estado | 
| nombre | string | Nombre del estado |
### _Example Response_
```json
{
 "eoc_cod": 1,
 "nombre": "Cancelado"
}
```

## Obtener EstadoOrdenCompra
Obtiene todos los estados.
- **Request:** GET `/estado-orden-compra`

### Response Parameters
| Parameter | Type | Description |
| ---------- | --------- | --------- |
| eoc_cod | intenger | ID del estado | 
| nombre | string | Nombre del estado | 

### _Example Response_
```json
{
 [
  {
    "eoc_cod": 1, 
    "nombre": "Enviado"
    "telefono": "2616564993"
  },
  {
    "eoc_cod": 2, 
    "nombre": "Cancelado"
    "telefono": "2616564993"
  },
 ]
}
```

## Actualizar EstadoOrdenCompra
Actualiza el estado especificado con los parámetros cambiados en el body.
- **Request:** PATCH `/estado-orden-compra/{eoc_cod}`

### Request Form Data
| Parameter | Type | Description |
| ---------- | --------- | --------- |
| eoc_cod | intenger | ID del estado | 
| nombre | string | Nombre del estado |

### _Example Request_
```json
{
 "nombre": "EstadoNuevo"
}
```
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| eoc_cod | intenger | ID del estado- | 
| nombre | string | Nombre del estado |

### _Example Response_
```json
{
 "eoc_cod": 1,
 "nombre": "Cancelado"
}
```

## Eliminar EstadoOrdenCompra
Elimina el estado de orden compra especificado en el código
- **Request:** DELETE `/estado-orden-compra/{eoc_cod}`
### Response Parameters
| Parameter | Type | Description | 
| ---------- | --------- | --------- | 
| eoc_cod | intenger | ID del estado- | 
| nombre | string | Nombre del estado |

### _Example Response_
```json
{
 "eoc_cod": 1,
 "nombre": "Cancelado"
}
```