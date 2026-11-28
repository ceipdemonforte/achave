A CHAVE VR — rebuild de inicio / prototipo

Archivos:
- index.html: aplicación WebGL con importmap para Three.js y módulos addons.
- a_chave.glb: modelo 3D del usuario.

Para test PC:
1. Extraer todos los archivos.
2. En la carpeta ejecutar: python -m http.server 8000
3. Abrir http://localhost:8000

Para teléfono/Meta Quest:
- Publicar la carpeta en un host HTTPS (GitHub Pages, Netlify, etc.).
- Abrir URL con navegador Android/Meta Quest Browser.

No se debe abrir con file:// para probar el modelo GLB.
Este prototipo sigue siendo experimental. Usa importmap/CDN (necesita Internet), colisión simplificada y geometría provisional para variantes Santiago/Norte.
