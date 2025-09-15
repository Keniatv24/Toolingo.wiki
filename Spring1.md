#  Wiki – Implementación en Django
## 1. Página de entregable (puntos 1–4)
- Identidad del equipo
<img width="528" height="535" alt="Captura de pantalla 2025-09-04 125324" src="https://github.com/user-attachments/assets/f6633041-059d-4f5b-b1ee-c6c61bad9809" />


### Nombre del proyecto: 
## **Toolingo**
###  Descripción corta:
 Marketplace digital para alquiler de equipos y herramientas cerca de tu ubicación.

### Objetivo: 
facilitar el alquiler de herramientas de manera segura y accesible para usuarios que requieren equipos por días.

### Alcance:

- Publicación de artículos con imágenes y descripciones.

- Búsqueda y filtrado por categoría, ubicación y precio.

- Sistema de reservas y contacto entre usuarios.

### Actores involucrados:

- Propietario: publica sus artículos para alquiler.

- Arrendatario: consulta, reserva y califica artículos.

- Administrador: gestiona usuarios, categorías y contenidos.

### Beneficios:

- Reduce costos de adquisición de equipos.

- Promueve la economía colaborativa.

- Plataforma segura con autenticación y pagos.

## Diagramas

- Diagrama de clases:
<img width="2843" height="2090" alt="DiagramaSprint2(editando)" src="https://github.com/user-attachments/assets/ef35b651-1247-415f-8b8b-6d300a9e8962" />


- Diagrama de arquitectura:
<img width="956" height="693" alt="image" src="https://github.com/user-attachments/assets/6325b43c-8c1e-40f0-a4ba-53d05bc22f80" />


## Guía de estilo de programación
A continuación se describen las reglas de programación adoptadas en el proyecto Toolingo, organizadas por capas (modelos, serializadores, controladores/vistas, rutas y frontend). El objetivo es mantener consistencia, claridad y seguridad en todo el desarrollo.

### Principios generales

- Claridad sobre complejidad: nombres explícitos, código sencillo y comprensible.

- Consistencia: mantener las mismas convenciones en todos los módulos.

- Seguridad y privacidad por defecto: no exponer datos sensibles sin control.

- UI/UX limpia: HTML semántico, clases utilitarias de Tailwind, y JavaScript modular.

### Modelos (catalog/models.py)

- Clases en CamelCase (ejemplo: Articulo, Categoria).

- Campos en snake_case (ejemplo: precio_por_dia, disponibilidad_global).

- Se definen choices para campos categóricos (ejemplo: estado).

- Se utilizan índices en campos de búsqueda y filtrado (slug, creado, precio_por_dia).

- Métodos de instancia limitados a lógica de dominio (ejemplo: get_portada_url).

### Serializadores (catalog/serializers.py)

- Se emplea ModelSerializer para mapear modelos ↔ JSON.

- Se exponen solo los campos estrictamente necesarios.

- Para imágenes se generan URLs absolutas usando el request del contexto.

- Se incluye información básica del propietario en un campo calculado, controlando qué datos se exponen (nombre, email, teléfono).

- Campos calculados se implementan con SerializerMethodField.

### Controladores y Vistas (catalog/views.py)

- Se implementan con ViewSets de Django REST Framework.

  **Uso de permisos personalizados:**

- Lectura pública para cualquier usuario.

- Escritura y edición restringida al propietario (IsOwnerOrReadOnly).

- Consultas optimizadas con select_related y prefetch_related.

- Filtros y ordenación definidos en un archivo independiente (filters.py).

- Vistas HTML simples se limitan a renderizar plantillas con contexto mínimo.

### Rutas (App/urls.py)

- Todas las rutas de API bajo el prefijo /api/.

- Recursos en plural y en minúsculas: /api/articulos/, /api/categorias/.

- Página de catálogo: /catalogo/.

- Vista de detalle público de artículos: /articulo/<uuid:id>/.

### Plantillas y Frontend (Tailwind + JavaScript)

- HTML semántico con estructura clara (header, main, section).

- Clases Tailwind agrupadas por función: tipografía, espaciado, color, efectos.

- JavaScript organizado en funciones pequeñas con nombres en camelCase.

- Uso de fetch con validación de respuestas y manejo de errores (try/catch).

- Estados de carga y mensajes de error en interfaz (Cargando…, Artículo no encontrado).

### Navegación limpia:

- Enlaces a detalle: /articulo/{id}/.

- Enlaces a API: /api/articulos/{id}/ (target _blank).

  **Manejo de errores**

- API devuelve errores claros con códigos estándar (400, 403, 404).

- Frontend muestra mensajes amigables en caso de fallo.

### Seguridad

- Autenticación mediante JWT en cabeceras (Authorization: Bearer).

- Datos sensibles del propietario controlados; se expone solo lo estrictamente necesario.

- Validación de archivos en subidas (tipo y tamaño).

- Variables sensibles gestionadas con .env.