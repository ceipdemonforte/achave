A CHAVE VR — prototipo

Contén:
- index.html: prototipo WebGL, controles PC/móvil e entrada WebXR.
- a_chave.glb: modelo 3D facilitado polo usuario.

Para probar:
1. Extrae o ZIP.
2. Servir a carpeta por HTTPS ou servidor local (non abrir index.html directamente con file://).
   Por exemplo: python -m http.server 8000 e abrir http://localhost:8000 (para PC).
3. Para Meta Quest, publica en HTTPS (GitHub Pages/Netlify) e abre o URL no navegador Meta Quest.
4. Pulsar Entrar en VR; activar o modo VR. Lanza co gatillo de cada controlador.

Nota: é un prototipo inicial. A detección de acerto usa unha esfera de proximidade ao centro do modelo, non colisións exactas das aspas. Para unha versión escolar final convén incorporar variantes da chave, puntuación configurable, selección de distancia, calibración e tutorial.

Selector de modalidades: Vigo (modelo GLB aportado), Santiago tipo Palmela (geometría provisional) e Norte xiratoria (geometría provisional). Estas dúas geometrías alternativas son representacións didácticas simplificadas, non modelos históricos exactos.
