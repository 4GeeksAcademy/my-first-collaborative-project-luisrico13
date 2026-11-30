# Maison Rive — prototipo de tienda online

Prototipo visual y navegable para una marca ficticia de moda contemporánea de inspiración francesa. Está construido con **HTML semántico y Tailwind CSS** (CDN oficial de navegador), sin React ni frameworks de JavaScript.

## Vistas

- `index.html`: inicio, campaña, novedades y favoritos.
- `catalog.html`: catálogo de 20 productos y filtros de muestra.
- `product.html`: detalle con selector visual de talla y cantidad, descripción y Schema.org `Product`.
- `cart.html`: bolsa con 3 productos y resumen del pedido.
- `checkout.html`: formulario de demostración, organizado en datos personales, envío y tarjeta.
- `styles.css`: ajustes mínimos compartidos.

La navegación entre vistas funciona desde los enlaces HTML. Varias acciones son solamente visuales: no hay inventario, filtros, carrito persistente ni pagos reales. **No introduzcas datos de tarjeta reales.** Para una tienda real se requiere integrar una plataforma de pagos segura y servicios de backend.

## Cómo abrirlo

El proyecto es estático. Puedes abrir `index.html` en el navegador o usar el servidor de la plantilla:

```bash
pip3 install flask
python3 server.py
```

Después abre `http://localhost:3000`.

Tailwind se carga desde su CDN de navegador, por lo que requiere conexión a internet. Las fotografías de muestra también se sirven desde Unsplash.

## SEO y accesibilidad

Cada página incorpora título, descripción, idioma, viewport, estructura semántica, textos alternativos y navegación con enlaces. La página de inicio incluye datos estructurados `Organization`; la ficha incorpora `Product` y una oferta en euros. Las URLs canónicas y el dominio `example.com` son marcadores provisionales: deben sustituirse por el dominio definitivo antes de publicar. Los enlaces legales son también marcadores visuales.

## Flujo de Git recomendado

El trabajo se preparó en `feature/store-prototype`, no directamente en `main`. Para cumplir el flujo colaborativo del equipo, publicar esa rama, abrir un PR con la descripción de los cambios, revisar y luego fusionar desde GitHub. No se hizo push ni se abrió un PR automáticamente.
