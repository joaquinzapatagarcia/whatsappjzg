# whatsappjzg

Puerta digital mínima de Joaquín Zapata: una sola página, una sola acción, WhatsApp.

## Configuración necesaria

En `index.html`, sustituye esta línea:

```js
const WHATSAPP_NUMBER = "34600000000";
```

por el número real completo, con prefijo internacional y sin `+`, espacios ni guiones. Ejemplo de formato español:

```js
const WHATSAPP_NUMBER = "34612345678";
```

El mensaje inicial también se puede cambiar en la constante `MESSAGE`.

## Publicación con GitHub Pages

1. Abre **Settings → Pages** en el repositorio.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Elige la rama `main` y la carpeta `/ (root)`.
4. Guarda.

Para usar `joaquinzapata.com`, configura después el dominio personalizado desde GitHub Pages y ajusta los registros DNS del dominio.

## Diseño

- HTML, CSS y JavaScript nativos.
- Sin dependencias ni analítica.
- Optimizado para móvil, áreas seguras de iPhone y accesibilidad.
- Carga prácticamente inmediata.
