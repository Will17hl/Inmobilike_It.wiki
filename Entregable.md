
## 1. Aspectos generales

### Logo del equipo

![WhatsApp Image 2026-03-22 at 15 25 48](https://github.com/user-attachments/assets/b38d7844-65b8-42af-82e2-77d8501f212a)
### Modelo Verbal Definitivo

**Consiste en:** 
Una plataforma inmobiliaria digital que conecta a personas interesadas en adquirir o arrendar propiedades con asesores (anfitriones) que las ofertan, brindando herramientas de filtrado de búsqueda, visualización y gestión de transacciones.

**Alcance del proyecto:** 
El proyecto abarca desde el registro de usuarios con roles diferenciados (huésped/comprador y anfitrión/asesor), la gestión CRUD de propiedades (con imágenes y ubicación), un buscador avanzado por filtros, sistema de favoritos, chat en tiempo real o mensajería entre el cliente y el asesor, y la integración de reservas mediante un sistema de pagos simulado (Stripe).

**Actores involucrados:**
1. **Usuario Final (Comprador/Arrendatario):** Puede explorar, filtrar, marcar favoritos, realizar pagos/reservas y comunicarse con los asesores.
2. **Asesor Inmobiliario (Anfitrión):** Crea y gestiona sus propiedades, atiende los mensajes de los interesados y visualiza sus transacciones/ventas.
3. **Administrador del Sistema:** Tiene acceso al panel administrativo de Django para gestionar usuarios, propiedades y transacciones de forma centralizada.

**Beneficio de la propuesta:** 
Centralizar y agilizar el proceso de búsqueda y contacto para bienes raíces en una plataforma unificada, segura y fácil de usar, disminuyendo los tiempos de intermediación y ofreciendo una experiencia visual e interactiva mejorada al usuario.

### Diagrama de clases



```mermaid
classDiagram
    class User {
        +String username
        +String email
        +String password
        +save()
        +delete()
        +__str__() String
    }
    class AgentProfile {
        +String phone
        +String agency_name
        +save()
        +__str__() String
    }
    class Location {
        +String city
        +String neighborhood
        +String address
        +save()
        +__str__() String
    }
    class Property {
        +String title
        +String description
        +String operation
        +Decimal price
        +Integer bedrooms
        +Integer bathrooms
        +Decimal area_m2
        +Boolean is_active
        +save()
        +delete()
        +__str__() String
    }
    class PropertyImage {
        +Image image
        +URL image_url
        +Boolean is_cover
        +save()
        +delete()
        +__str__() String
    }
    class PropertyPayment {
        +Decimal amount
        +String currency
        +String status
        +String stripe_session_id
        +DateTime paid_at
        +save()
        +__str__() String
    }
    class Favorite {
        +DateTime created_at
        +save()
        +delete()
        +__str__() String
    }
    
    class Conversation {
        +DateTime created_at
        +DateTime updated_at
        +save()
        +__str__() String
    }
    class Message {
        +String content
        +DateTime created_at
        +Boolean is_read
        +save()
        +__str__() String
    }
    
    %% Clase de lógica de negocios (Servicios)
    class PropertyService {
        <<Service>>
        +list_active_properties(filters) QuerySet
        +get_property_detail(property_id) Property
        +get_agent_properties(agent) QuerySet
        +get_cover_image(property_obj) PropertyImage
        +get_property_images(property_obj) QuerySet
        +create_property(agent, location_form, property_form, files) Property
    }

    User "1" -- "0..1" AgentProfile : Perfil de anfitrión
    Location "1" <-- "0..*" Property : Ubicada en
    AgentProfile "1" <-- "0..*" Property : Administrada por
    
    Property "1" <-- "0..*" PropertyImage : Tiene
    Property "1" <-- "0..*" PropertyPayment : Recibe pago
    User "1" <-- "0..*" PropertyPayment : Paga
    
    User "1" <-- "0..*" Favorite : Marca
    Property "1" <-- "0..*" Favorite : Marcada como
    
    Property "1" <-- "0..*" Conversation : Acerca de
    User "1" <-- "0..*" Conversation : Comprador
    User "1" <-- "0..*" Conversation : Asesor
    
    Conversation "1" <-- "0..*" Message : Contiene
    User "1" <-- "0..*" Message : Remitente
    
    %% Relación de uso
    PropertyService ..> Property : Gestiona >
    PropertyService ..> PropertyImage : Crea >

```


### Diagrama de Arquitectura MVT

```mermaid
flowchart TD
    U[Navegador] --> URL[urls.py]
    URL --> VIEW[views.py]
    VIEW --> MODEL[models.py]
    MODEL --> DB[(PostgreSQL)]
    DB --> MODEL
    MODEL --> VIEW
    VIEW --> TEMPLATE[HTML]
    TEMPLATE --> VIEW
    VIEW --> U

    %% Relaciones
    Cliente -- 1. Petición HTTP (GET/POST) --> R
    R -- 2. Enruta ---> V
    V -- 3. Consulta / Guarda datos ---> M
    M -- 4. SQL Queries ---> DB
    DB -- 5. Retorna resultados ---> M
    M -- 6. Envía objetos (QuerySets) ---> V
    V -- 7. Inyecta contexto ---> T
    T -- 8. Renderiza HTML ---> V
    V -- 9. Respuesta HTTP (HTML/JSON) ---> Cliente
```
*(Nota: El cliente interactúa enviando peticiones al servidor, que a través de sus urls llega a una Vista. La Vista coordina con los Modelos para obtener datos de la BD y finalmente renderiza un Template para responderle al cliente).* '''

---


## 2. Guía de Estilo de Programación

Para este proyecto hemos decidido adoptar la guía de estilo de programación oficial de Python, **PEP 8**, combinada con las buenas prácticas de la documentación de Django.

**¿Cómo se usa esta guía en el proyecto?**
* **Nombres de variables y funciones:** Se utiliza el formato `snake_case` (todo en minúscula separado por guiones bajos) de manera descriptiva (e.g., `checkout_session`, `property_obj`).
* **Nombres de Clases (Modelos):** Se utiliza el formato `PascalCase` (e.g., `PropertyPayment`, `AgentProfile`).
* **Documentación y Comentarios:** Se deben agregar docstrings `""" ... """` al inicio de clases y métodos complejos. Los comentarios `#` deben usarse para explicar el "por qué" y no el "qué".
* **Imports:** Deben estar ordenados al inicio del archivo. Primero las librerías estándar de Python, luego las de Django, luego paquetes de terceros (como Stripe) y por último los imports locales de la propia aplicación.
* **Indentación:** Se deben utilizar 4 espacios por cada nivel de indentación (no usar tabulaciones).

---


## 3. Reglas de Programación del Proyecto Django


### Reglas para Controladores (Vistas / `views.py`)
1. **Seguridad obligatoria:** Toda vista que requiera autenticación debe estar decorada con `@login_required` o usar mixins si son clases.
2. **Validación de Roles:** Las operaciones exclusivas de asesores (crear propiedades) deben validar que el usuario tenga el rol y permisos correspondientes usando permisos personalizados o métodos de validación.
3. **No queries complejas en templates:** Toda la lógica de extracción de base de datos se debe resolver en la vista y pasar pre-calculada como *contexto*.
4. **Respuestas adecuadas:** En caso de que se solicite un registro que no existe, se debe devolver un `Http404` explícito o usar el atajo `get_object_or_404()`.

### Reglas para Modelos (`models.py`)
1. **Nombres en Singular:** El nombre de la clase del modelo debe ser singular (e.g., `Property`, no `Properties`).
2. **Método `__str__` obligatorio:** Todos los modelos deben tener implementado un método `__str__` que devuelva un valor legible.
3. **Campos por defecto controlados:** Si un campo es opcional en los formularios, debe tener `blank=True, null=True` o valores por defecto.

### Reglas para Rutas (`urls.py`)
1. **Nombres de rutas (Namespaces):** Se debe definir la variable `app_name` en cada archivo `urls.py` de aplicación.
2. **Atributo Name obligatorio:** Toda ruta debe estar asociada a una vista y tener asociado el parámetro `name="nombre_ruta"` para invocarla desde los templates sin quemar URLs (`reverse` o `url`).

### Reglas para Plantillas (Templates / `html`)
1. **Extensión Base:** Toda vista final debe extender indefectiblemente de `base.html` utilizando la etiqueta `{% extends "base.html" %}`.
2. **HTML Estándar:** Todos los templates deben ser en formato HTML. No se permite inyección de librerías enteras en el HTML directamente a menos que sea en los bloques destinados a CSS/JS (`{% block extra_css %}`).
