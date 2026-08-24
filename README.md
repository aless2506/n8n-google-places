# Scrapear Datos Google Maps (n8n Workflow)

Workflow de **n8n** que realiza una búsqueda en Google Maps y extrae las URLs de los sitios web encontrados en los resultados.

##  Descripción

Este workflow automatiza la extracción de URLs de negocios listados en Google Maps para una búsqueda determinada (por defecto: `consultoria seo barcelona`). El resultado final es una lista de URLs únicas, sin duplicados.

## 🔧 Nodos del workflow

| # | Nodo | Tipo | Función |
|---|------|------|---------|
| 1 | **When clicking 'Execute workflow'** | Manual Trigger | Punto de entrada manual para ejecutar el workflow |
| 2 | **HTTP Request** | HTTP Request | Hace una petición GET a la URL de búsqueda de Google Maps |
| 3 | **Code in JavaScript** | Code | Extrae URLs del HTML/JSON de respuesta usando una expresión regular |
| 4 | **Split Out** | Split Out | Convierte el array de URLs en items individuales |
| 5 | **Remove Duplicates** | Remove Duplicates | Elimina URLs repetidas |

### Flujo de datos

```
Manual Trigger → HTTP Request → Code (regex) → Split Out → Remove Duplicates
```

## Configuración

### URL de búsqueda
El nodo **HTTP Request** apunta a:
```
https://www.google.com/maps/search/consultoria+seo+barcelona
```
Para buscar otro rubro o ciudad, edita esta URL reemplazando el término de búsqueda (usa `+` en vez de espacios).

### Expresión regular de extracción
El nodo **Code in JavaScript** usa la siguiente regex para capturar URLs, excluyendo dominios que empiecen con `lw-` (subdominios internos de Google):
```js
/https:\/\/(?!.*(lw-)+)([\w-]+\.[\w-]+)/gi
```

## Cómo usarlo

1. Importa el archivo `ScrapearDatosGoogleMaps.json` en tu instancia de n8n (**Workflows → Import from File**).
2. (Opcional) Edita la URL del nodo **HTTP Request** con tu búsqueda deseada.
3. Ejecuta el workflow manualmente con el botón **"Execute workflow"**.
4. Revisa la salida del nodo **Remove Duplicates**: contendrá la lista final de URLs únicas.

##  Limitaciones y consideraciones

- **Contenido dinámico**: Google Maps carga sus resultados mediante JavaScript. Una petición HTTP simple (sin renderizado de navegador) puede no devolver el HTML completo con todos los resultados, por lo que la extracción podría ser incompleta o inconsistente.
- **Términos de servicio de Google**: hacer scraping de Google Maps puede infringir los Términos de Servicio de Google. Se recomienda evaluar alternativas oficiales como la **Google Places API** para un uso confiable y conforme a las políticas.
- **Sin manejo de errores**: el workflow no contempla reintentos, timeouts personalizados ni validación si la petición HTTP falla.
- **Regex frágil**: la expresión regular captura dominios de forma genérica y podría incluir URLs no deseadas (CDNs de Google, recursos estáticos, etc.) que requieran un filtrado adicional.

## Requisitos

- Instancia de n8n (self-hosted o cloud) con los nodos base: `HTTP Request`, `Code`, `Split Out`, `Remove Duplicates`.
- No requiere credenciales adicionales en su forma actual (usa una petición HTTP anónima).

##  Posibles mejoras

- Reemplazar el nodo HTTP Request por un renderizador de navegador headless (ej. Puppeteer/Playwright vía un nodo de scraping) para obtener el contenido dinámico completo.
- Migrar a la **Google Places API** para mayor fiabilidad y cumplimiento de términos.
- Agregar manejo de errores y reintentos en la petición HTTP.
- Parametrizar la búsqueda (ciudad, rubro) mediante variables de entorno o un nodo `Set` en vez de hardcodear la URL.
