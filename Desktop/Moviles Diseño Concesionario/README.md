# Aplicación móvil para un Concesionario

## 1. Descripción
Aplicación móvil que permite a los usuarios explorar vehículos disponibles en un concesionario, consultar detalles de cada modelo, registrarse para guardar favoritos y contactar con el vendedor.  
El objetivo es digitalizar la experiencia de compra de los vehículos, brindando acceso rápido y ordenado a la información además de una interfaz sencilla enfocada en todos los usuarios que tengan intención de comprar un vehículo sin importar su edad o problema de visión.

## 2. Requisitos
### Funcionales:
- Registro y autenticación de usuarios.
- Catálogo de autos en formato de galería.
- Ficha detallada de cada vehículo (imágenes, precio, especificaciones, vendedor).
- Búsqueda y filtrado por modelo, precio y características.
- Posibilidad de guardar autos como favoritos.
- Contacto directo con el concesionario.

### No funcionales:
- Interfaz simple e intuitiva.
- Compatibilidad con Android e iOS.
- Respuesta rápida en carga de imágenes y catálogos.
- Seguridad en almacenamiento de datos de usuarios.

---

## 3. Historias de usuario
1. **Como comprador**, quiero registrarme en la aplicación para poder guardar autos en favoritos.  
2. **Como cliente**, quiero navegar por un catálogo de autos con fotos y precios para comparar opciones.  
3. **Como usuario registrado**, quiero ver información detallada de un auto (precio, descripción, contacto del vendedor) para tomar decisiones de compra.

---

## 4. Prototipo de la app
Se consideran **3 pantallas clave**:
Esta pantalla sería una simulación de como entrar a la aplicación.
![Pantalla Inicial](PantallaInicial.png)
1. **Pantalla de inicio de sesión/registro**: formulario con usuario, correo y contraseña. 
![Registro del usuario en nuestra app](Registro.png)
2. **Pantalla de catálogo**: galería de autos con scroll y opción de búsqueda. 
 ![Catálogo de los vehículos ](Catálogo.png)
3. **Pantalla de detalle del vehículo**: imagen destacada, precio, datos del vendedor y botones de acción (guardar, contactar).
![Interés en alguno de los vehículos disponibles](InterésVehículo.png)


## 5. Diagrama de navegación
```mermaid
flowchart TD
    A[Inicio - Splash] --> B[Registro / Login]
    B --> C[Catálogo de Autos]
    C -->|Seleccionar Auto| D[Detalle de Vehículo]
    D -->|Guardar| E[Favoritos]
    D -->|Contactar| F[Formulario de Contacto]
    C --> G[Búsqueda / Filtros]


