Idk I'm drunk 
```mermaid
classDiagram
    Venta "1" --> "1..*" VentaDetalle
    VentaDetalle "*" --> "1" Articulo

    Articulo "*" --> "1" Proveedor : "Predeterminado"
    Articulo "1" --> "*" ArticuloProveedor
    ArticuloProveedor "*" --> "1" Proveedor
    Articulo "1" --> "1" ArticuloModeloInventario
    ArticuloModeloLoteFijo  --|> ArticuloModeloInventario
    ArticuloModeloIntervaloFijo  --|> ArticuloModeloInventario
    

    OrdenCompra "1" --> "1..*" OrdenCompraArticulo
    OrdenCompra "*" --> "1" Proveedor
    OrdenCompra "*" --> "1" EstadoOrdenCompra
    OrdenCompraArticulo "*" --> Articulo
    
    namespace Ventas {
        class Venta{
            -int ventaCodigo
            -Date ventaFecha
        }

        class VentaDetalle{
            -int ventaDetalleRenglon
            -int ventaDetalleCantidad
        }
    }

    namespace Inventario {
        class Articulo{
            -int articuloCod
            -float articuloCostoAlmacenamiento
            -float articuloDemanda
            -float articuloDesviacionEstandarDemanda
            -Date articuloFechaBaja
            -float articuloNivelServicio
            -string articuloNombre
            -float articuloStock
        }

        class ArticuloProveedor {
            -float apCargoPedido
            -float apCostoCompra
            -float apCostoPedido
            -int apDemoraEntrega
            -Date apFechaBaja
            -float apPrecioUnitario
            -int apPuntoPedido
        }

        class ArticuloModeloInventario {
            -int AMIStockSeguridad
        }

        class ArticuloModeloIntervaloFijo {
            -Date fechaProximoPedido
            -int intervaloPedido
            -int inventarioMax
        }

        class ArticuloModeloLoteFijo {
            -int loteOptimo
            -int puntoPedido
        }

        class Proveedor {
            -int proveedorCod
            -Date proveedorFechaBaja
            -string proveedorNombre
            -string proveedorTelefono
        }
    }

    namespace Ordenes {
        class OrdenCompra {
            -int OCNro
            -Date fechaInicio
        }

        class OrdenCompraArticulo {
            -int OCARenglon
            -int OCACantidad
        }

        class EstadoOrdenCompra {
            -int EOCCod
            -Date EOCFechaBaja
            -string EOCNombre
        }
    }
   


```