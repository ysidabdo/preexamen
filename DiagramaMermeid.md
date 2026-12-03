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
        +string nombre
    }
    class Venta{
        +int numeroFactura
        +date fecha
    }

    Cliente -- "*" Venta
    Vendedor -- "*" Venta
    Producto -- "*" Venta
    Proveedor "*" -- TipoDocumento
    Cliente "*"-- TipoDocumento
    Producto "*" -- Proveedor
    Inventario "*" -- Producto
```

  
