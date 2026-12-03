```mermaid
classDiagram 
    class Cliente{
        +string nombre
        +string apellido
        +int edad
        +long documento
    }
    class TipoDocumento{
        +string nombre
    }
    class Vendedor{
        +string nombre
        +string apellido
        +long documento
    }
    class Producto{
        +string nombre
        +decimal precio
    }
    class Inventario {
        +int cantidad
    }
    class Proveedor{
        +string nit
        +string nombre
    }
    class Venta{
        +int numeroFactura
        +date fecha
    }

    Cliente -- "*" Venta
    Vendedor -- "*" Venta
    Producto -- "*" Venta
    Cliente "*"-- TipoDoc
```
```merumento
    Producto "*" -- Proveedor
    Inventario "*" -- Producto
