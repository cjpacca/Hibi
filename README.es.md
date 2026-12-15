<p align="center">
  <img src="assets/hibi-logo.png" alt="Logo de Hibi" width="112" height="112" />
</p>

<h1 align="center">Hibi</h1>

<p align="center">
  <strong>Observa tus días, cultiva tu camino.</strong><br/>
  Un acompañante personal rápido, <em>local-first</em> y sin juicios para tus hábitos, memoria viva, árboles de habilidades, vínculos, agenda, notas y autoobservación objetiva.
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.es.md"><strong>Español</strong></a> ·
  <a href="https://github.com/cjpacca/Hibi/releases/tag/v1.0.0">Descargar v1.0.0</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.0.0-5E8366?style=flat-square" alt="Release v1.0.0" />
  <img src="https://img.shields.io/badge/Linux-AppImage-3D6A61?style=flat-square&logo=linux&logoColor=white" alt="Linux AppImage" />
  <img src="https://img.shields.io/badge/Windows-.exe-4F8394?style=flat-square&logo=windows&logoColor=white" alt="Instalador Windows" />
  <img src="https://img.shields.io/badge/Local--First-100%25%20Offline-A88F6B?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Licencia-MIT-887BA8?style=flat-square" alt="Licencia MIT" />
</p>

---

## Filosofía

La mayoría de las apps de hábitos convierten tu vida en culpa y rachas rojas. **Hibi** (*"días"* en japonés) propone lo contrario: **observar sin juzgar**.

Tú decides qué registrar: lectura, ejercicio, horas de sueño, agua, tiempo en el celular, momentos emocionales o cualquier hábito personal. Hibi te ofrece un espacio sereno, cálido y táctil —inspirado en la papelería japonesa y la estética acogedora de Studio Ghibli— donde ves mapas de calor, estadísticas y correlaciones objetivas; el juicio siempre queda en tus manos.

---

## Descarga e Instalación (`v1.0.0`)

Descarga los instaladores desde la página de **[Releases (v1.0.0)](https://github.com/cjpacca/Hibi/releases/tag/v1.0.0)**:

| Plataforma | Archivo | Cómo instalar y abrir |
| :--- | :--- | :--- |
| **Linux (x86_64)** | `Hibi_*.AppImage` | Clic derecho → *Propiedades → Permitir ejecutar como programa* (o ejecuta `chmod +x Hibi_*.AppImage`) y haz doble clic para abrirlo. |
| **Windows (x64)** | `Hibi_*_setup.exe` | Haz doble clic en el instalador `.exe` y sigue los pasos del asistente (incluye instalador automático de WebView2 si hace falta). |

> **100% Privado y Offline:** Hibi **no requiere cuenta, nube ni conexión a internet**. Toda tu información vive localmente en tu equipo dentro de una única base de datos SQLite (`hibi.db`).

---

## Guía de Uso — Cómo funciona cada espacio

### 1. Hoy — Tu pantalla viva de bienvenida
- Te recibe con un saludo dinámico según el momento del día (*amanecer, mañana, tarde, noche*) y una escena ilustrada suave.
- Resume de un vistazo tus hábitos de hoy, recordatorios vencidos de *"Última vez que..."*, próximos eventos de agenda, progreso en tus árboles y tu check-in diario opcional.
- Desde la esquina inferior izquierda (o cabecera móvil) puedes alternar entre **Día Washi** y **Noche de Luciérnagas**, activar/silenciar los **efectos de sonido orgánicos** o abrir **Ajustes y estética**.

### 2. "Última vez que..." — Memoria viva
- Pensado para eventos irregulares o poco frecuentes (*cambiar sábanas, ir al dentista, limpiar la PC, cortarse el cabello, llamar a un amigo*).
- Pulsa **Registrar ahora** (o elige cualquier fecha pasada con nota) para ver cuánto tiempo pasó, tu promedio e intervalos mínimo/máximo, y señales suaves de cadencia (*en calma, pronto, vencido*).

### 3. Hábitos y Analítica Profunda
Crea cualquier hábito eligiendo entre **5 tipos**:
- **Sí / No (`boolean`)** — Marca rápida diaria + opción de *Mínimo viable*.
- **Contador (`counter`)** — Suma o resta ocurrencias (`+1`, `−1` o `0`).
- **Cantidad / Tiempo (`quantity`)** — Registra minutos, horas, páginas, vasos, etc.
- **Escala 1–5 (`scale`)** — Evalúa intensidad, calidad o enfoque.
- **Observación (`observation`)** — Anota momentos neutrales sin metas ni presión.

**Frecuencias flexibles y colores semánticos:**
- Configura cada hábito como *Diario, Cada X horas, Días específicos de la semana, X veces por semana, Cada N días* (marca automáticamente los días de descanso programado en el mapa de calor) o *Libre*.
- Puedes definir **Meta ideal**, **Mínimo viable** y **Máximo viable**:
  - **Cumplido / Meta ideal:** se pinta con el **color más llamativo** de la atmósfera.
  - **No cumplido / Parcial / Fuera de límite:** usa **colores distintos y notablemente más tenues**.
  - **Sin registro ese día:** **no se colorea**.
- Haz clic en el nombre del hábito (o en **Analítica**) para abrir su **mapa de calor anual interactivo** (clic en cualquier día para registrar, editar o marcar descanso), tendencias de 12 semanas / 12 meses / 4 trimestres, distribución por día/hora, comparativa de 30 días y diario de notas.

### 4. Árbol de Habilidades Visual
- Diseña árboles libres para cualquier meta personal sobre un lienzo interactivo con zoom y desplazamiento.
- Coloca la **Meta principal arriba** y ramifica sus hitos y habilidades hacia abajo.
- Vincula nodos con tus **hábitos reales** y eventos de *"Última vez que..."* mediante XP híbrido y reglas personalizadas (*N días seguidos recientes haciendo o evitando un hábito*, *cantidad mínima en X días*, *dependencias de nodos hijos* o *hitos manuales*). Cada cambio en un hábito actualiza el árbol al instante.

### 5. CRM Personal, Agenda Unificada y Cuaderno de Notas
- **Vínculos (CRM):** Fichas de personas importantes con cumpleaños, fechas especiales, lista de *qué hacer / qué evitar*, frecuencia deseada de contacto e historial sincronizado bidireccionalmente con *"Última vez que..."*.
- **Agenda unificada:** Calendario mensual que reúne tus eventos y recordatorios recurrentes junto a los cumpleaños y aniversarios del CRM.
- **Cuaderno Markdown:** Notas ligeras en Markdown con etiquetas, fijado, búsqueda y enlaces bidireccionales a hábitos, personas, árboles o eventos.

### 6. Espejo — Autoobservación Objetiva
- Check-in diario opcional (*estado de ánimo, energía, etiquetas y reflexión*).
- Cruza cualquier par de variables (hábitos, ánimo, energía) en ventanas de 30, 60 o 90 días para observar promedios condicionales y correlación de Pearson ($r$) sin juicios.
- Revisa tu **Postal Mensual**, un resumen visual sereno de todo tu mes.

### 7. Motor de Atmósferas Modular
Personaliza la paleta global de cada módulo o dale a **cada hábito, recuerdo, árbol o persona** su propia identidad:
- **22 paletas curadas Día/Noche** (*Té Matcha, Sakura, Lluvia Pizarra, Linterna Ámbar, Noche Índigo, Cacao Cálido…*).
- **64 íconos SVG orgánicos**, **9 texturas suaves de papel**, **10 animaciones ambientales** (*Lluvia serena, Luciérnagas, Pétalos flotando, Linterna…*) y **8 perfiles de sonido orgánico**.
- Guarda tus combinaciones favoritas como presets reutilizables.

---

## Privacidad, Datos Locales y Respaldos

Toda tu información permanece siempre en tu dispositivo:
- **Linux:** `~/.local/share/app.hibi.desktop/hibi.db`
- **Windows:** `%APPDATA%\app.hibi.desktop\hibi.db`

Desde **Ajustes y estética → Respaldos locales y sincronización** puedes:
- **Exportar e importar respaldos JSON** en modo *Fusionar* o *Reemplazar* (ideal para mover tus datos entre Linux y Windows).
- **Crear copias instantáneas SQLite `.db`** (`VACUUM INTO`) en tu carpeta local `backups/`.

---

## Tecnologías Utilizadas

| Capa | Tecnología | Rol en Hibi |
| :--- | :--- | :--- |
| **Contenedor Nativo y Empaquetado** | [Tauri v2](https://v2.tauri.app/) | Aplicación nativa ligera multiplataforma (`.AppImage`, `.deb`, `.exe`, `.msi`, Android) |
| **Motor Backend y Analítica** | [Rust](https://www.rust-lang.org/) | Comandos IPC rápidos, cálculo de estadísticas/correlaciones, migraciones e integridad |
| **Base de Datos Local** | [SQLite](https://www.sqlite.org/) con `rusqlite` embebido | Almacenamiento *local-first* sin servidores, con UUIDv7, borrado lógico y bitácora de sincronización |
| **Interfaz de Usuario** | [Svelte 5](https://svelte.dev/) + [TypeScript](https://www.typescriptlang.org/) | UI reactiva de grano fino con Runes y tipado estricto |
| **Estilos** | [Tailwind CSS v4](https://tailwindcss.com/) | Sistema de diseño Día/Noche y variables dinámicas para el Motor de Atmósferas |
| **Audio** | Web Audio API | Sintetizador procedural de sonidos orgánicos (sin archivos de audio externos) |
| **Visualización de Datos** | SVG Nativo | Mapas de calor interactivos, gráficos de tendencias, correlaciones y lienzo del Árbol de Habilidades |

---

## Licencia

Hibi se distribuye bajo la **Licencia MIT**. Consulta [`LICENSE`](LICENSE) para más detalles.
