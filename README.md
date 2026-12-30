# SK·Vision AR/VR Box

Aplicación web autocontenida de realidad mixta (AR/VR Box estéreo SBS) optimizada para **Redmi Note 13 4G (Snapdragon 685, AMOLED 6.67" 20:9)**:

- **Cámara trasera `1280×720 @ 30 FPS`** con fallback automático.
- **Render WebGL y giroscopio 3DoF a 60 FPS**, desacoplados de **MediaPipe Hands Lite** limitado a **16 FPS** (`320×240`).
- **Graffiti 3D en el aire** con suavizado LERP + Catmull-Rom, retícula 3D y límite de memoria/vértices.
- **Menú espacial por gesto** (palma abierta 1 s o mirada al gatillo inferior): 6 colores neón, 3 grosores (`Fino`, `Medio`, `Fat Cap`), `Deshacer`, `Borrar todo`, YouTube, Cast y Web/Chat.
- **YouTube y Web/Chat flotantes en ambos ojos (SBS)** con opacidad ajustable.
- **`cast.html`** para transmitir PC / PS5 Remote Play por WebRTC P2P con perfil `720p30 / 720p60`.
