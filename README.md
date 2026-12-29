# Next KS3 Tracker

Web para llevar el seguimiento de anuncios del ZX Spectrum Next KS3: vendedores, precios, cambios y ventas.

https://menyiques.github.io/next-ks3-tracker/

- No se conecta a Wallapop: los anuncios se apuntan a mano o desde el archivo `data.json`.
- La lista de anuncios vive en `data.json` y se actualiza cada día con los anuncios activos en Wallapop (altas, bajas y cambios de precio). Al abrir la página, la lista del repositorio se fusiona con tus marcas.
- Tus marcas (reservado, vendido, retirado) se guardan solo en el navegador (`localStorage`). Para pasarlas a otro dispositivo, usa **Exportar copia** e **Importar**.
- Es un único `index.html`, sin dependencias.
