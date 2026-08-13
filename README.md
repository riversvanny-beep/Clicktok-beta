# Clicktok

App móvil (iOS/Android) construida con React Native + Expo, enfocada en el ritmo y la música cubana. Funciona como TikTok: feed vertical de videos, transmisiones en vivo, y un sistema de monetización para creadores con cobro vía Transfermóvil (código QR).

## Funciones incluidas en este prototipo

- **Inicio** — feed vertical de videos con scroll tipo TikTok, likes, comentarios y compartidos.
- **Live** — transmisiones en vivo con lista de streams activos, sala en vivo con chat y regalos.
- **Subir** — pantalla para grabar o elegir un video de la galería.
- **Cobros** — cálculo de monetización según seguidores (1K seguidores = $1,000 USD, 1M seguidores = $10,000 USD) y generación de código QR para cobrar vía Transfermóvil.
- **Perfil** — perfil del creador con estadísticas y grid de videos.

## Cómo correr el proyecto

1. Instala las dependencias:
   ```
   npm install
   ```
2. Inicia el proyecto con Expo:
   ```
   npm start
   ```
3. Escanea el código QR con la app **Expo Go** (Android/iOS) desde tu celular, o presiona `a` / `i` en la terminal para abrir un emulador.

## Estructura del proyecto

```
clicktok/
├── App.js                     # Punto de entrada
├── app.json                   # Configuración de Expo
├── src/
│   ├── components/
│   │   └── GlitchText.js      # Texto con efecto de aberración cromática (marca)
│   ├── data/
│   │   └── mockData.js        # Datos de ejemplo (videos, lives, chat)
│   ├── navigation/
│   │   └── TabNavigator.js    # Navegación por pestañas inferior
│   ├── screens/
│   │   ├── FeedScreen.js
│   │   ├── LiveScreen.js
│   │   ├── LiveRoomScreen.js
│   │   ├── UploadScreen.js
│   │   ├── CobrosScreen.js
│   │   └── ProfileScreen.js
│   └── theme/
│       └── colors.js          # Paleta de colores y reglas de monetización
```

## Pendiente para producción

- Conectar el feed y los lives a un backend real (API + base de datos).
- Integrar autenticación de usuarios.
- Reemplazar el QR de ejemplo por una integración real con Transfermóvil (actualmente el QR codifica un JSON de ejemplo con el monto y el creador).
- Subida real de video (cámara, compresión, almacenamiento en la nube).
- Pruebas en dispositivos físicos iOS y Android antes de publicar en las tiendas.
