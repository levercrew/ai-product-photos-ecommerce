# Fotos de producto con IA para ecommerce: crea contenido con Claude y el MCP de DesignerBox

Convierte una foto real de tu producto en recortes limpios, escenas, anuncios y vídeos cortos desde un chat de Claude. Aquí tienes una skill de Claude, cinco prompts, una lista de fotos de ejemplo y las normas de imagen de Google Shopping y Meta.

La skill tiene una regla por encima de las demás: el producto de la imagen debe ser el producto que recibe el comprador.

[Ver la skill](skills/product-photos-to-content/SKILL.md) | [Lista de fotos de ejemplo](examples/shot-list.csv) | [Leer la guía](https://www.levercrew.com/es/blog/anuncios-con-ia-fotos-de-producto/) | [English](README.md)

## Qué puedes crear

| Contenido | Herramienta de DesignerBox | Para qué |
|---|---|---|
| Recorte limpio | `remove_background` | Página de producto, Google Shopping |
| Producto en una escena | `edit_image` | Página de producto, email, redes sociales |
| Anuncio en cada formato | `product_ad` | Anuncios de Meta, stories |
| Varios productos juntos | `flat_lay` | Packs, guías de regalo, email |
| Otro ángulo de cámara | `photo_angles` | Ideas para una escena. La IA inventa los lados que no ve |
| Mejor luz | `spotlight` | Fotos oscuras o planas |
| Ropa en una persona | `virtual_try_on` | Moda, con la foto de una persona que ha dado su permiso |
| Vídeo corto de moda | `fashion_video` | Reels y anuncios, plan Premium |

## Preparación en 5 minutos

**1. Comprueba tu plan.** Para usar tus propias fotos y publicar en tiendas y anuncios necesitas DesignerBox Pro, 35 € al mes con pago mensual (precio visto en España el 30 de diciembre de 2026). El vídeo empieza en Premium, 75 €. Las imágenes de los planes Free y Basic son para uso personal. Cada imagen gasta créditos de tu plan. Desde el 1 de enero de 2027, en la UE solo las empresas con un NIF-IVA válido pueden contratar un plan de pago.

**2. Conecta DesignerBox.** En Claude, añade un conector personalizado con la dirección `https://mcp.designerbox.ai/api` e inicia sesión. En Claude Code, ejecuta este comando, escribe `/mcp` e inicia sesión:

```bash
claude mcp add --transport http designerbox https://mcp.designerbox.ai/api
```

**3. Añade la skill.** En Claude Code:

```bash
npx skills add levercrew/ai-product-photos-ecommerce
```

En la app de Claude, crea un ZIP de la carpeta `skills/product-photos-to-content` y súbelo donde tu cuenta muestra las skills. La skill está en inglés, pero Claude te contesta en tu idioma.

## Cinco prompts para copiar

Adjunta cada vez la foto real de tu producto y cambia los detalles de nuestro ejemplo.

### 1. Lista de fotos

~~~text
Te adjunto fotos de 3 productos y una lista de datos de cada uno. Planifica 4 imágenes
por producto: un recorte limpio, una en uso, un detalle de cerca y un anuncio. Haz una
tabla con producto, imagen, canal, formato, herramienta de DesignerBox y créditos. Dame
el total de créditos. No hagas nada hasta que apruebe la lista.
~~~

### 2. Foto de producto limpia

~~~text
Quita el fondo de esta foto en DesignerBox. Enséñame el resultado junto al original.
Comprueba los bordes, el color y cada palabra de la etiqueta. No añadas sombra, texto ni
logo.
~~~

### 3. Producto en uso

~~~text
Pon este producto en una escena real: una mesa de madera en una tienda pequeña, con luz
de día suave desde la izquierda. Deja la forma, el color, la etiqueta y el tamaño
exactamente como en mi foto. Sin personas y sin texto añadido. Haz 2 versiones en 4:5 y
dime qué detalles han cambiado.
~~~

### 4. Anuncio en dos formatos

~~~text
Haz una imagen de anuncio de este producto en 4:5 y en 9:16. La idea del anuncio: la
base se cierra sin precinto. Usa un fondo liso y deja espacio libre arriba para un
titular. No escribas texto en la imagen. Dime los créditos antes de empezar.
~~~

### 5. Comprobación del producto

~~~text
Compara cada imagen que has hecho con mi foto original. Haz una tabla con forma, color,
texto de la etiqueta, piezas, material y tamaño en la escena. Escribe IGUAL o CAMBIADO
en cada celda y di qué ha cambiado. Marca como RECHAZADA cada imagen con un cambio.
~~~

## Comprueba cada imagen antes de publicarla

- [ ] La misma forma, y un tamaño que encaja en la escena
- [ ] El mismo color que el producto real
- [ ] Cada palabra y cada número de la etiqueta son correctos
- [ ] Las mismas piezas y la misma cantidad
- [ ] El mismo material y acabado
- [ ] El logo en su sitio, y en ningún otro
- [ ] Sin opiniones, clientes ni certificados falsos

## Normas de imagen por canal

| Canal | Norma |
|---|---|
| Google Shopping, imagen principal | Muestra el artículo exacto, con 500 x 500 px como mínimo. Sin precio, texto, marca de agua, borde ni logo añadido |
| Google Shopping, imágenes con IA | El archivo debe conservar la etiqueta IPTC `trainedAlgorithmicMedia`. Compruébalo después de comprimirlo |
| Anuncio en el feed de Facebook | 4:5, 1440 x 1800 px |
| Anuncio en Reels de Instagram | 9:16, 1440 x 2560 px. Sin texto en el 14 % superior ni en el 35 % inferior |
| Unión Europea | Desde el 2 de agosto de 2026, las empresas deben avisar cuando una imagen realista hecha con IA puede pasar por real |

Fuentes: [normas de imagen de Google](https://support.google.com/merchants/answer/6324350?hl=es), [Google e imágenes con IA](https://support.google.com/merchants/answer/14743464?hl=es), [anuncios de Meta](https://www.facebook.com/business/ads-guide/update/image), [artículo 50 del Reglamento de IA](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50). No es asesoramiento legal.

## De la imagen a la publicación

Para convertir las imágenes aprobadas en carruseles y programarlos, usa nuestro otro repositorio: [de Claude Design a redes sociales](https://github.com/levercrew/claude-design-social-media/blob/main/README.es.md).

## Quién lo mantiene

[LeverCrew](https://www.levercrew.com/es/), una agencia de marketing con IA para equipos de ventas y marketing, en Barcelona y Madrid. Creamos [contenido con IA para tiendas online](https://www.levercrew.com/es/contenido-ia/). Uno de nuestros fundadores dirige DesignerBox. Contacto: info@levercrew.com

## Licencia

Puedes usarlo, cambiarlo y compartirlo gratis, también en el trabajo: [licencia MIT](LICENSE). Los nombres de productos y las marcas son de sus propietarios.
