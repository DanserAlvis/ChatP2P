# ChatP2P 💬

ChatP2P es una aplicación de mensajería de escritorio descentralizada (Peer-to-Peer) construida con tecnologías web modernas. Diseñada con la estética **Fluent Design de Windows 11**, permite la comunicación segura y directa entre usuarios sin necesidad de servidores centrales.

![ChatP2P Screenshot](./screenshot.png)
*(Puedes subir una captura de pantalla a la carpeta raíz y llamarla screenshot.png para que se vea aquí)*

## ✨ Características

* **P2P Puro:** Conexión directa entre pares usando WebRTC (PeerJS).
* **Diseño Windows 11:** Efectos Mica, Acrylic, y animaciones fluidas.
* **Chat Privado y Grupal:** Salas de chat globales y mensajes directos 1 a 1.
* **Transferencia de Archivos:** Envío de adjuntos arrastrar-y-soltar o mediante clip 📎.
* **Zumbidos:** ¡Vuelven los clásicos! Envía zumbidos que hacen vibrar la ventana y suenan.
* **Emojis:** Selector de emojis nativo integrado.
* **Notificaciones:** Alertas visuales y sonoras en segundo plano.

## 🛠️ Tecnologías Usadas

* **Core:** [React](https://reactjs.org/) + [Vite](https://vitejs.dev/)
* **Desktop Wrapper:** [Electron](https://www.electronjs.org/)
* **Red:** [PeerJS](https://peerjs.com/)
* **Estilos:** CSS3 (Variables, Flexbox, Animations)

## 🚀 Instalación y Desarrollo

Para ejecutar este proyecto localmente:

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/TU_USUARIO/ChatP2P.git](https://github.com/TU_USUARIO/ChatP2P.git)
    cd ChatP2P
    ```

2.  **Instalar dependencias:**
    ```bash
    npm install
    ```

3.  **Correr en modo desarrollo:**
    ```bash
    npm run dev
    ```

## 📦 Crear Ejecutable (.exe)

Para generar el instalador de Windows:

```bash
npm run dist
