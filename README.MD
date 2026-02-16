# Diagramas - Inicio de Sesión

## Diagrama de Clases

```mermaid
classDiagram
    class InicioDeSesion {
        -usuario : String
        -contrasena : String
    }

    class Servicio {
        +iniciarSesion(usuario, contrasena)
    }

    InicioDeSesion --> Servicio : utiliza
```

---

## Diagrama de Flujo

```mermaid
flowchart TD
    A[Inicio] --> B[Ingresar usuario y contraseña]
    B --> C{¿Datos correctos?}
    C -- Sí --> D[Acceso concedido]
    C -- No --> E[Mostrar mensaje de error]
    E --> B
```
