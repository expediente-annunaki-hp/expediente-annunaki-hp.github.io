# 📋 Expediente Annunaki — Hoja de Personaje Digital

Hoja de personaje interactiva para el librojuego **Expediente Annunaki** de David Velasco (https://www.david-velasco.net/), diseñada para usarse desde el navegador del móvil sin necesidad de instalación ni conexión a internet.

## 🃏 Sobre el juego

**Expediente Annunaki** (https://www.expedienteanunnaki.com/expediente-anunnaki-librojuego/) es un librojuego de aventuras de ciencia ficción. Esta hoja de personaje cubre todos los campos del sistema de juego oficial:

- Atributos: Fuerza (FUE), Destreza (DES), Percepción (PER) — de 0 a 6
- Puntos de Vida (PV), Puntos de Destino (PD), Puntos de Experiencia (PX)
- Profesiones: Periodista, Detective, Escritor, Traficante, Guardaespaldas, Ladrón
- Sistema de protecciones por zona corporal (Cabeza, Tronco, Brazos, Piernas)
- Sistema de armas con atributo base (FUE o DES) y modificador
- Inventario con límite de objetos según profesión

---

## 🛠️ Tecnología

Un único archivo HTML autocontenido, sin dependencias externas ni frameworks:

- **HTML / CSS / JavaScript** puro
- Fuentes: [Google Fonts](https://fonts.google.com/) — Orbitron, Rajdhani, Share Tech Mono
- Almacenamiento: `localStorage` del navegador
- Sin librerías, sin build step, sin servidor

---

## 📄 Licencia

Este proyecto es un fan-made de uso libre. No tiene afiliación oficial con David Velasco, el creador de Expediente Annunaki.

## ✨ Funcionalidades

### Pestañas
La hoja está organizada en **6 pestañas** navegables pulsando los iconos de la barra inferior o **deslizando horizontalmente** en la pantalla:

| Pestaña | Contenido |
|---|---|
| 🪪 **Identidad** | Nombre, edad, país, profesión, navegación (zona/escena) |
| ⚡ **Atributos** | FUE / DES / PER, Puntos de Vida, Puntos de Destino, Puntos de Experiencia |
| ⚔️ **Combate** | Resumen de combate propio + adversario, tabla de bonus por zona |
| 🎒 **Equipo** | Inventario, objetos especiales, arma, protecciones |
| 🧠 **Habilidades** | Lista de habilidades del personaje |
| 📝 **Notas** | Bloc de notas de aventura de pantalla completa |

### Dados 🎲
Pulsa el botón **"Mostrar dados"** bajo el título para desplegar dos dados de 6 caras. Toca cualquiera para lanzar ambos a la vez con animación.

### Casillas de daño
- Las casillas de **Puntos de Vida** y **Puntos de Destino** se marcan en orden (no se puede marcar la 3 sin tener la 1 y la 2 marcadas).
- Al marcar **todas las casillas**, aparece un aviso para confirmar el incremento automático del stat y el reinicio de las casillas.

### Pestaña Combate
- Los datos propios (FUE, DES, arma, protecciones) se sincronizan automáticamente desde las otras pestañas y son de solo lectura.
- Los **Puntos de Vida en combate son independientes** de los de la pestaña Atributos para poder gestionar el combate sin alterar la ficha base.
- El botón **Resetear combate** limpia al adversario y restaura tus PV al valor de la ficha.

### Inventario dinámico
- El número máximo de objetos en el inventario es **6**, excepto si la profesión elegida es **Ladrón**, en cuyo caso el límite es **7**.

### Zona Segura 💾
Sistema de guardado de partida en un punto seguro:
- **Guardar zona**: guarda una instantánea completa del estado actual (pide confirmación).
- **Restaurar zona**: vuelve al estado guardado (pide confirmación). Las **notas no se restauran** (son independientes).
- Muestra el número de zona guardada actualmente.

### Exportar / Importar partida
Permite trasladar la partida entre dispositivos:
- **Exportar**: descarga un archivo `.json` con toda la partida (nombre del personaje y fecha en el nombre del archivo).
- **Cargar**: selecciona un `.json` previamente exportado para restaurar la partida en cualquier dispositivo (pide confirmación).

---

## 💾 Almacenamiento

Todos los datos se guardan automáticamente en el **localStorage** del navegador. Si refrescas la página o la cierras y vuelves a abrirla, encontrarás todo exactamente como lo dejaste.

> ⚠️ El localStorage es específico del navegador y dispositivo. Para cambiar de dispositivo, usa la función **Exportar / Cargar partida**.

---

## 📱 Requisitos

- Cualquier navegador moderno (Chrome 80+, Firefox 75+, Safari 13+)
- No requiere conexión a internet (salvo para cargar las fuentes tipográficas de Google Fonts la primera vez)
- Compatible con Android e iOS

---