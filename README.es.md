<p align="center">
  <img src="assets/hibi-logo.png" alt="Logo de Hibi" width="112" height="112" />
</p>

<h1 align="center">Hibi</h1>

<p align="center">
  <strong>Observa tus días, cultiva tu camino.</strong><br/>
  Un acompañante móvil rápido, <em>local-first</em> y sin juicios para Android: hábitos, memoria viva, árboles de habilidades, vínculos, agenda, notas y autoobservación objetiva.
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.es.md"><strong>Español</strong></a> ·
  <a href="https://github.com/cjpacca/Hibi/releases/tag/v1.0.0">Descargar APK (v1.0.0)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.0.0-5E8366?style=flat-square" alt="Release v1.0.0" />
  <img src="https://img.shields.io/badge/Android-APK%20(ARM64)-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android APK" />
  <img src="https://img.shields.io/badge/Local--First-100%25%20Offline-A88F6B?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Licencia-MIT-887BA8?style=flat-square" alt="Licencia MIT" />
</p>

---

## Filosofía

La mayoría de las apps de hábitos convierten tu vida en culpa y rachas rojas. **Hibi** (*"días"* en japonés) propone lo contrario: **observar sin juzgar**.

Tú decides qué registrar: lectura, ejercicio, horas de sueño, agua, tiempo en el celular, emociones o cualquier hábito personal. Hibi te ofrece un espacio sereno, cálido y táctil en tu celular Android —inspirado en la papelería japonesa y la calidez de Studio Ghibli— donde observas mapas de calor, estadísticas y correlaciones objetivas; el criterio siempre es tuyo.

---

## Descarga e Instalación (`v1.0.0`)

Descarga el instalador para Android desde la página de **[Releases (v1.0.0)](https://github.com/cjpacca/Hibi/releases/tag/v1.0.0)**:

1. Descarga **`Hibi-v1.0.0-android.apk`** (o `app-universal-debug.apk`) en tu teléfono Android.
2. Abre el archivo `.apk` y concede permiso de *"Instalar aplicaciones desconocidas"* si Android lo solicita.
3. Abre **Hibi**: no necesita cuenta, registro ni conexión a internet.

> **100% Privado y Offline:** Toda tu información se guarda localmente en tu celular dentro de una base SQLite embebida (`hibi.db`).

---

## Guía de Uso

### 1. Hoy — Tu espacio vivo de bienvenida
- Te recibe con un saludo dinámico según el momento del día (*amanecer, mañana, tarde, noche*) y una escena ilustrada suave.
- Resume tus hábitos de hoy, recordatorios vencidos de *"Última vez que..."*, próximos eventos de agenda, árboles activos y tu check-in diario opcional.
- Desde los botones superiores puedes cambiar entre **Día Washi** y **Noche de Luciérnagas**, activar/silenciar el **sonido orgánico** o abrir **Ajustes y estética**.

### 2. Hábitos — Diseñado para el pulgar
- **Lista rápida y Tarjetas:** Alterna entre **Lista rápida** (marca decenas de hábitos en segundos con botones táctiles de 1 toque, `+1` / `0` y micro-cinta de 5 días) y **Tarjetas** (tarjetas completas con atmósfera).
- **Filtro de Pendientes y *Swipe* de días:** Toca **Pendientes** para ver solo lo que falta hoy, o **desliza el dedo izquierda/derecha** para moverte entre Ayer, Hoy y Mañana.
- **5 tipos de hábitos:** Sí/No (`boolean`), Contador (`counter`), Cantidad/Tiempo (`quantity`), Escala 1–5 (`scale`) y Observación libre (`observation`).
- **Frecuencias inteligentes y colores semánticos:** Diario, Cada X horas, Días de la semana, X veces por semana, Cada N días (con descanso automático en el mapa de calor) o Libre. Lo cumplido brilla con el **color más llamativo**; lo parcial o fuera de límite usa **tonos distintos más tenues**; los días sin registro **no se colorean**.
- **Mapa de calor anual interactivo:** Toca cualquier hábito para editar cualquier día pasado directamente en el mapa de calor y ver tendencias de 12 semanas / 12 meses / 4 trimestres, horarios y diario de notas.

### 3. "Última vez que..." — Memoria viva
- Registra eventos poco frecuentes (*cambiar sábanas, ir al dentista, cortarse el cabello, llamar a un amigo*).
- Muestra tiempo transcurrido, promedio e intervalos mínimo/máximo, historial editable con notas y alertas suaves de cadencia (*en calma, pronto, vencido*).

### 4. Árbol de Habilidades Visual
- Crea árboles libres hacia cualquier meta personal sobre un lienzo táctil con desplazamiento y *pinch-to-zoom* (**Meta en el tope**, hitos hacia abajo).
- Vincula nodos a tus hábitos reales y eventos de *"Última vez que..."* mediante XP híbrido y reglas personalizadas (*N días seguidos recientes haciendo o evitando un hábito*, *cantidad mínima*, *nodos hijos* o *hitos manuales*).

### 5. CRM Personal, Agenda Unificada y Cuaderno Markdown
- **Vínculos (CRM):** Fichas de personas importantes con cumpleaños, fechas especiales, *qué hacer / qué evitar*, frecuencia de contacto e historial sincronizado bidireccionalmente con *"Última vez que..."*.
- **Agenda unificada:** Calendario mensual que reúne eventos recurrentes con cumpleaños y aniversarios del CRM.
- **Cuaderno Markdown:** Notas en Markdown ligero con etiquetas, fijado, búsqueda y enlaces bidireccionales a hábitos, personas, árboles o eventos.

### 6. Espejo — Autoobservación Objetiva
- Check-in diario opcional (*ánimo, energía, etiquetas y reflexión*).
- Cruza cualquier par de variables en 30, 60 o 90 días con promedios condicionales y correlación de Pearson ($r$) sin juicios, además de tu **Postal Mensual**.

### 7. Motor de Atmósferas Modular
Personaliza cada módulo —y **cada hábito, recuerdo, árbol o persona individual**— con:
- **22 paletas curadas Día/Noche**, **64 íconos SVG orgánicos**, **9 texturas suaves de papel**, **10 animaciones ambientales**, **8 perfiles de sonido orgánico** y presets propios reutilizables.

---

## Privacidad y Respaldos

En **Ajustes y estética → Respaldos locales y sincronización** puedes:
- **Exportar y compartir respaldos JSON** directo desde Android (compatible con compartir de Android).
- **Importar respaldos JSON** en modo *Fusionar* o *Reemplazar* (compatible con historiales convertidos desde Loop Habit Tracker).
- **Crear copias instantáneas SQLite `.db`** (`VACUUM INTO`) en tu teléfono.

---

## Tecnologías Utilizadas

| Capa | Tecnología | Rol en Hibi |
| :--- | :--- | :--- |
| **Contenedor Móvil** | [Tauri v2 Mobile](https://v2.tauri.app/) | Aplicación nativa ligera para Android (`.apk` / `.aab`) |
| **Motor Backend y Analítica** | [Rust](https://www.rust-lang.org/) | Comandos IPC nativos, cálculo de estadísticas/correlaciones, migraciones e integridad |
| **Base de Datos Local** | [SQLite](https://www.sqlite.org/) con `rusqlite` embebido | Almacenamiento *local-first* offline con UUIDv7 y bitácora de sincronización |
| **Interfaz de Usuario** | [Svelte 5](https://svelte.dev/) + [TypeScript](https://www.typescriptlang.org/) | UI móvil reactiva con Runes y tipado estricto |
| **Estilos** | [Tailwind CSS v4](https://tailwindcss.com/) | Sistema de diseño Día/Noche y variables para el Motor de Atmósferas |
| **Audio** | Web Audio API | Sintetizador procedural de sonidos orgánicos (sin archivos externos) |
| **Visualización de Datos** | SVG Nativo | Mapas de calor interactivos, tendencias, correlaciones y lienzo táctil del Árbol |

---

## Licencia

Hibi se distribuye bajo la **Licencia MIT**. Consulta [`LICENSE`](LICENSE) para más detalles.
