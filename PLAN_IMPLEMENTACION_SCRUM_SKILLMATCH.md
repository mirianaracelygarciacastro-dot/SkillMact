# Plan de Implementación Scrum — Proyecto SkillMatch

**Proyecto:** SkillMatch (Plataforma móvil colaborativa de intercambio de habilidades entre estudiantes)  
**Institución:** Instituto Superior Tecnológico Alberto Enríquez  
**Carrera / Área:** 3ro Nivel en Desarrollo de Software  
**Responsable de la propuesta:** García Castro Mirian Aracely *(Mirian García)*  
**Fecha de la propuesta:** 17/11/2026  
**Fecha del plan de implementación:** 07/12/2026  
**Proyecto base en workspace:** `SkillMatc/` (inicializado con Expo SDK 58 y React Native 0.88.1)  

---

## 1. Alineación de la Propuesta con la Tecnología de la Guía

La propuesta original contempla el desarrollo de **SkillMatch** para conectar estudiantes que desean enseñar y aprender habilidades mediante perfiles, búsqueda de compatibilidad, chat y gamificación (retos e insignias), con una interfaz moderna basada en Material Design y **paleta de colores morados**.

Para ejecutar este proyecto siguiendo exactamente el enfoque y stack de la *Guía de investigación y aprendizaje autónomo*, se adapta la implementación al ecosistema multiplataforma **React Native + Expo**, manteniendo la **arquitectura en 3 capas** y la compilación en la nube con **EAS Build**:

| Aspecto | Propuesta Original | Implementación Adaptada (Stack de la Guía) | Estado en `SkillMatc/` |
| :--- | :--- | :--- | :--- |
| **Plataforma / SDK** | Android Studio | **Expo SDK 58** (`~58.1.1`) + **Expo Go** (Android e iOS) | Ya instalado |
| **Framework y Lenguaje** | Java + XML | **React Native 0.88** (`0.88.1`) + **TypeScript** (`~6.0.3`) | Ya instalado |
| **Navegación** | Activities / Intents | **Expo Router** (`~58.0.34`, rutas por archivos en `src/app/`) | Ya instalado |
| **Estilos e Interfaz** | XML / Material Design (morado) | **`StyleSheet` + Flexbox** + `Ionicons` con paleta morada | Base en `src/constants/theme.ts` |
| **Persistencia y Datos** | Firebase | **Capa local `AsyncStorage` (JSON)** en `src/lib/storage.ts` *(desacoplada para futura integración con Firebase/API)* | Por instalar (`npx expo install`) |
| **Feedback e Imágenes** | Nativos Android | **`expo-haptics`**, **`expo-image`** (`~58.0.19`) y opcional `expo-camera` | `expo-image` instalado; resto por instalar |
| **Compilación / Entrega** | APK local en Android Studio | **EAS Build** (`eas build -p android --profile preview`) y **EAS Update** | Por configurar (`eas.json`) |

---

## 2. Arquitectura en 3 Capas (Patrón de la Guía aplicado a SkillMatch)

Al igual que en la guía, las pantallas nunca manipulan directamente el almacenamiento ni el hardware: solicitan datos y operaciones a `src/data/` y `src/lib/`, manteniendo el código modular y fácil de probar en Expo Go.

```mermaid
flowchart TD
    subgraph C1["Capa 1: Pantallas · src/app/ con Expo Router"]
        A1["Auth: login.tsx / registro.tsx\nInicio de sesión y registro"]
        A2["Explorar: (tabs)/index.tsx\nBúsqueda de estudiantes compatibles"]
        A3["Chat: (tabs)/chat.tsx y chat/[id].tsx\nMensajería entre compañeros"]
        A4["Retos: (tabs)/retos.tsx\nRetos activos e insignias"]
        A5["Perfil: (tabs)/perfil.tsx\nHabilidades, intereses y nivel"]
    end

    subgraph C2["Capa 2: Datos y Lógica · src/data/ y src/lib/"]
        D1["src/data/estudiantes.ts\nPerfiles, habilidades y algoritmo de match"]
        D2["src/data/retos.ts\nRetos colaborativos e insignias"]
        L1["src/lib/storage.ts\nSesión, chats y progreso en JSON"]
    end

    subgraph C3["Capa 3: Módulos del Dispositivo · Expo SDK 58"]
        M1["@react-native-async-storage/async-storage"]
        M2["expo-haptics"]
        M3["expo-image / expo-camera (opcional perfil)"]
    end

    A1 --> L1
    A2 --> D1
    A2 --> L1
    A3 --> L1
    A4 --> D2
    A4 --> L1
    A5 --> D2
    A5 --> L1

    L1 --> M1
    A3 --> M2
    A4 --> M2
    A5 --> M3
```

### 2.1 Estructura de Carpetas Objetivo en `SkillMatc/`

> Nota: El proyecto existente en `SkillMatc/` utiliza `src/` como raíz de código con el alias `@/* -> ./src/*` configurado en `tsconfig.json`.

```text
SkillMatc/
├── src/
│   ├── app/
│   │   ├── _layout.tsx            # Stack raíz + redirección según sesión activa
│   │   ├── login.tsx              # Pantalla de inicio de sesión
│   │   ├── registro.tsx           # Registro de estudiante (carrera, habilidades, intereses)
│   │   ├── chat/
│   │   │   └── [id].tsx           # Sala de conversación individual con un compañero
│   │   └── (tabs)/
│   │       ├── _layout.tsx        # Barra de pestañas morada (#6A1B9A) con Ionicons
│   │       ├── index.tsx          # Pestaña 1: Explorar / Estudiantes compatibles
│   │       ├── chat.tsx           # Pestaña 2: Bandeja de chats
│   │       ├── retos.tsx          # Pestaña 3: Retos e insignias
│   │       └── perfil.tsx         # Pestaña 4: Perfil del estudiante
│   ├── data/
│   │   ├── estudiantes.ts         # Catálogo base + cálculo de compatibilidad (%)
│   │   └── retos.ts               # Catálogo de retos, puntajes e insignias
│   ├── lib/
│   │   └── storage.ts             # Persistencia con AsyncStorage (skillmatch:*)
│   ├── constants/
│   │   └── theme.ts               # Paleta morada Material Design (primario, acento, superficies)
│   └── hooks/
│       └── use-color-scheme.ts    # Soporte claro/oscuro existente
├── app.json                       # Configuración Expo (scheme, permisos si se usa cámara)
├── eas.json                       # Perfil preview para APK
├── investigacion.md               # Investigación guiada (12 preguntas con fuentes oficiales)
└── README.md                      # Documentación de ejecución y capturas
```

---

## 3. Marco Scrum del Proyecto

### 3.1 Roles Scrum
* **Product Owner:** Responsable de priorizar las funcionalidades de la propuesta (autenticación, perfil, búsqueda, chat, retos/insignias) y validar la experiencia visual morada.
* **Scrum Master:** Responsable de asegurar el cumplimiento de la metodología por Sprints, eliminar bloqueos técnicos (compatibilidad SDK 58, conexión QR/`--tunnel`, permisos) y mantener la bitácora de errores.
* **Development Team:** García Castro Mirian Aracely (desarrollo incremental, pruebas en Expo Go y compilación con EAS).

### 3.2 Ceremonias y Artefactos
* **Sprint Planning:** Al inicio de cada Sprint, selección de Historias de Usuario del Product Backlog y desglose en tareas técnicas.
* **Revisión en Expo Go (Sprint Review):** Al cierre de cada Sprint se valida el incremento funcional directamente en un teléfono físico con `npx expo start -c`.
* **Retrospectiva y Bitácora:** Registro de fallos encontrados, causa raíz y solución aplicada (requerido por la rúbrica de la guía).
* **Definition of Done (DoD) global:** Código TypeScript sin errores (`strict: true`), probado en dispositivo físico con Expo Go, interfaz coherente con paleta morada y documentado en el repositorio.

---

## 4. Product Backlog (Épicas e Historias de Usuario)

| ID | Épica | Historia de Usuario | Prioridad | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| **HU-01** | Base y Entorno | Como desarrolladora, quiero investigar los fundamentos de React Native/Expo y preparar el proyecto `SkillMatc` limpio con las dependencias del SDK 58 para iniciar sobre una base estable. | Alta | Sprint 1 |
| **HU-02** | Autenticación | Como estudiante, quiero registrarme e iniciar sesión con mis datos académicos para guardar mi perfil y progreso en la app. | Alta | Sprint 2 |
| **HU-03** | Perfil | Como estudiante, quiero gestionar mi perfil indicando las habilidades que puedo enseñar y los intereses que quiero aprender. | Alta | Sprint 2 |
| **HU-04** | Compatibilidad | Como estudiante, quiero buscar y filtrar compañeros compatibles según mis habilidades e intereses para encontrar con quién colaborar. | Alta | Sprint 3 |
| **HU-05** | Comunicación | Como estudiante, quiero abrir un chat con un compañero compatible y enviar mensajes para coordinar sesiones de aprendizaje. | Alta | Sprint 3 |
| **HU-06** | Gamificación | Como estudiante, quiero completar retos colaborativos y desbloquear insignias con puntaje para mantener la motivación en el aprendizaje. | Media | Sprint 4 |
| **HU-07** | Despliegue y Cierre | Como responsable del proyecto, quiero compilar el APK en la nube con EAS Build y documentar las evidencias técnicas para la entrega final. | Media | Sprint 4 |

---

## 5. Planificación Detallada por Sprints

### Sprint 1: Investigación Guiada, Setup de Dependencias y Tema Morado
* **Duración sugerida:** 1 semana académica *(o 4 horas intensivas siguiendo la guía)*
* **Objetivo del Sprint:** Completar la investigación teórica oficial, limpiar la plantilla de `SkillMatc`, instalar los paquetes compatibles con SDK 58 y definir el sistema visual morado.
* **Sprint Backlog (Tareas Técnicas):**
  1. **Investigación guiada (`investigacion.md`):** Responder los 4 bloques de la guía (Fundamentos, Componentes/Estado, Funciones del dispositivo y Publicación) citando `docs.expo.dev` y `reactnative.dev`.
  2. **Auditoría del proyecto existente (`SkillMatc/`):** Verificar Node.js LTS (v22+), ejecutar `npx expo start` y validar conexión en Expo Go (QR o `npx expo start --tunnel`).
  3. **Limpieza de plantilla:** Reorganizar o limpiar las pantallas de ejemplo (`explore.tsx` / `app-tabs.tsx`) conservando `src/hooks/use-color-scheme.ts` y `src/constants/theme.ts`.
  4. **Instalación de dependencias de la guía:**
     ```bash
     cd SkillMatc
     npx expo install @react-native-async-storage/async-storage expo-haptics @expo/vector-icons
     ```
     *(Opcional si se incluye foto de perfil con cámara: `npx expo install expo-camera` y declarar `cameraPermission` en `app.json`).*
  5. **Sistema de diseño morado (`src/constants/theme.ts`):** Definir tokens de color inspirados en Material Design:
     * Primario: `#6A1B9A` (morado profundo)
     * Secundario / Acento: `#8E24AA` / `#AB47BC`
     * Fondo claro / tarjetas: `#F8F5FC` / `#FFFFFF`
     * Éxito / Insignias: `#2E7D32` / `#FFB300`
* **Criterio de Aceptación (DoD):** `investigacion.md` completo, dependencias instaladas sin conflictos con SDK 58 y app base cargando en Expo Go con paleta morada configurada.

---

### Sprint 2: Capa de Datos, Autenticación y Perfil de Habilidades
* **Duración sugerida:** 1 semana académica *(o 3 horas prácticas)*
* **Objetivo del Sprint:** Construir las capas `src/data/` y `src/lib/`, habilitar la navegación raíz (`Stack`) + pestañas (`Tabs`) e implementar Registro, Login y Perfil.
* **Sprint Backlog (Tareas Técnicas):**
  1. **Modelos y catálogo (`src/data/estudiantes.ts`):**
     * Definir tipos `Estudiante` (`id`, `nombre`, `carrera`, `correo`, `password`, `ensena: string[]`, `aprende: string[]`, `bio`, `puntos`).
     * Precargar 6–8 perfiles estudiantiles de ejemplo (ej. *React Native, Python, Diseño UI, Base de Datos, Inglés, Matemáticas*) para pruebas inmediatas de compatibilidad.
  2. **Capa de persistencia (`src/lib/storage.ts`):**
     * Definir claves en `AsyncStorage`: `'skillmatch:usuario'`, `'skillmatch:usuarios'`, `'skillmatch:chats'`, `'skillmatch:retos'`.
     * Implementar funciones `registrarUsuario()`, `iniciarSesion()`, `obtenerSesion()`, `actualizarPerfil()`, `cerrarSesion()`.
  3. **Navegación (`src/app/_layout.tsx` y `src/app/(tabs)/_layout.tsx`):**
     * Configurar `Stack` raíz con rutas `login`, `registro`, `(tabs)` y `chat/[id]`.
     * Configurar 4 pestañas en `(tabs)/_layout.tsx` con `tabBarActiveTintColor: '#6A1B9A'`, `headerStyle: { backgroundColor: '#6A1B9A' }` e íconos `Ionicons` (`compass`, `chatbubbles`, `trophy`, `person`).
  4. **Pantallas de Auth (`login.tsx`, `registro.tsx`) y Perfil (`(tabs)/perfil.tsx`):**
     * Formularios validados con `TextInput` y `Pressable`.
     * Selector interactivo de etiquetas (*chips*) para habilidades que enseña e intereses que desea aprender.
* **Criterio de Aceptación (DoD):** Un estudiante puede registrarse, iniciar sesión, editar sus habilidades/intereses, cerrar la app y comprobar que su sesión y perfil persisten al reabrir.

---

### Sprint 3: Algoritmo de Compatibilidad y Chat Colaborativo
* **Duración sugerida:** 1 semana académica *(o 3 horas prácticas)*
* **Objetivo del Sprint:** Implementar la búsqueda inteligente de estudiantes compatibles y el sistema de mensajería entre compañeros.
* **Sprint Backlog (Tareas Técnicas):**
  1. **Lógica de compatibilidad (`src/data/estudiantes.ts`):**
     * Implementar `calcularCompatibilidad(yo, otro)`: calcula coincidencias mutuas (lo que `otro` enseña y `yo` quiero aprender, más lo que `yo` enseño y `otro` quiere aprender) y devuelve porcentaje de *match* y etiquetas en común.
  2. **Pantalla Explorar / Búsqueda (`src/app/(tabs)/index.tsx`):**
     * Barra de búsqueda por nombre o habilidad y filtros rápidos por categoría.
     * `FlatList` de tarjetas de estudiantes ordenadas por mayor compatibilidad, mostrando badge de porcentaje en morado, habilidades en común y botón *"Conectar / Chatear"*.
  3. **Persistencia de mensajes (`src/lib/storage.ts`):**
     * Tipo `Mensaje` (`id`, `chatId`, `emisorId`, `texto`, `fecha`) y funciones `leerMensajes(chatId)`, `enviarMensaje(chatId, texto)` y `listarConversaciones()`.
  4. **Pantallas de Chat (`src/app/(tabs)/chat.tsx` y `src/app/chat/[id].tsx`):**
     * Lista de conversaciones activas con último mensaje y hora (`toLocaleTimeString('es-EC')`).
     * Sala de chat con burbujas diferenciadas (morado `#6A1B9A` para mensajes propios, gris claro para recibidos), campo de envío y respuesta háptica (`Haptics.impactAsync`) al enviar.
* **Criterio de Aceptación (DoD):** El estudiante filtra compañeros compatibles, abre un chat desde una tarjeta de match, envía mensajes y estos permanecen guardados en `AsyncStorage`.

---

### Sprint 4: Retos e Insignias, Mejora Autónoma y Compilación EAS
* **Duración sugerida:** 1 semana académica *(o 2 horas prácticas)*
* **Objetivo del Sprint:** Completar el módulo de gamificación, añadir mejoras autónomas, generar el APK en la nube con EAS Build y consolidar la documentación de entrega.
* **Sprint Backlog (Tareas Técnicas):**
  1. **Catálogo de gamificación (`src/data/retos.ts`):**
     * Definir retos estudiantiles (ej. *"Completa tu perfil de habilidades"*, *"Haz tu primer match"*, *"Envía tu primer mensaje de mentoría"*, *"Comparte 3 recursos de estudio"*), puntajes e insignias (*Aprendiz Curioso*, *Mentor Colaborativo*, *Líder SkillMatch*).
  2. **Pantalla Retos e Insignias (`src/app/(tabs)/retos.tsx`):**
     * Resumen superior morado con total de puntos, barra de progreso y colección de insignias desbloqueadas/bloqueadas.
     * `FlatList` de retos con botón para marcar cumplimiento, actualización en `AsyncStorage` y vibración `Haptics.notificationAsync(Success)`.
  3. **Mejora Autónoma (Valor Agregado):**
     * Activar soporte de **Modo Oscuro** conectando `src/hooks/use-color-scheme.ts` con la paleta morada en `src/constants/theme.ts`.
     * *(Opcional)* Captura de foto de perfil con `expo-camera` o preparación de adaptador para sincronización futura con Firebase.
  4. **Compilación con EAS Build y Evidencias:**
     * Configurar `eas.json` con perfil `preview` (`"distribution": "internal"`, `"android": { "buildType": "apk" }`).
     * Ejecutar `eas login`, `eas build:configure` y `eas build -p android --profile preview`.
     * Actualizar `README.md`, completar **Bitácora de errores**, tomar capturas de pantalla de todas las pestañas y grabar video demostrativo (máx. 3 min).
* **Criterio de Aceptación (DoD):** APK generado sin errores, flujo completo (Auth → Perfil → Match → Chat → Retos/Insignias) validado en celular físico y entregables completos en GitHub.

---

## 6. Cronograma Tentativo Consolidado

| Sprint | Foco Principal | Historias | Tiempo Estimado | Incremento Verificable en Expo Go |
| :--- | :--- | :---: | :---: | :--- |
| **Sprint 1** | Investigación guiada, dependencias SDK 58 y tema morado | HU-01 | Semana 1 *(4 h)* | `investigacion.md` + proyecto `SkillMatc` limpio corriendo |
| **Sprint 2** | Capa de datos/storage, Auth (Login/Registro) y Perfil | HU-02, HU-03 | Semana 2 *(3 h)* | Registro, sesión persistente y perfil con habilidades |
| **Sprint 3** | Algoritmo de compatibilidad, Búsqueda y Chat | HU-04, HU-05 | Semana 3 *(3 h)* | Match entre estudiantes y chat funcional persistente |
| **Sprint 4** | Retos e insignias, Modo oscuro, EAS Build y cierre | HU-06, HU-07 | Semana 4 *(2 h)* | Gamificación completa, APK EAS, `README.md` y video |

---

## 7. Plan de Pruebas y Gestión de Errores Frecuentes

### 7.1 Pruebas Funcionales Mínimas por Sprint
* **Prueba de Autenticación (Sprint 2):** Registrar un usuario nuevo, cerrar Expo Go, volver a abrir con `npx expo start -c` y comprobar que mantiene la sesión y habilidades guardadas.
* **Prueba de Emparejamiento (Sprint 3):** Cambiar las habilidades de aprendizaje en Perfil y verificar que el orden y porcentaje de compatibilidad en *Explorar* se recalculen automáticamente usando `useFocusEffect`.
* **Prueba de Chat (Sprint 3):** Enviar 3 mensajes consecutivos en `chat/[id]` y confirmar que aparecen en la bandeja de `(tabs)/chat.tsx` ordenados por fecha reciente.
* **Prueba de Gamificación (Sprint 4):** Completar un reto en `(tabs)/retos.tsx`, confirmar vibración háptica, incremento de puntos y desbloqueo visual de la insignia correspondiente.

### 7.2 Errores Frecuentes de la Guía (Prevención en Bitácora)

| Síntoma | Causa | Acción Correctiva |
| :--- | :--- | :--- |
| `"Project is incompatible with this version of Expo Go"` | Desfase entre Expo Go instalado y SDK 58 | Actualizar Expo Go en el celular a la versión compatible con SDK 58. |
| `"Unable to resolve module"` | Paquete instalado con `npm install` o no instalado | Instalar siempre con `npx expo install <paquete>` y limpiar caché (`npx expo start -c`). |
| El código QR no conecta en laboratorio | Redes distintas o firewall | Iniciar el servidor con `npx expo start --tunnel`. |
| Pantalla en blanco al editar rutas en `src/app/` | Ruta inexistente o grupo `(tabs)` sin `_layout.tsx` | Verificar nombres exactos de archivos y reiniciar Metro con `-c`. |

---

## 8. Entregables Finales (Alineados a la Rúbrica de la Guía — 10 Puntos)

1. **`investigacion.md`** *(2 pts)*: 12 preguntas de la guía respondidas con palabras propias y fuentes oficiales.
2. **App funcionando en celular** *(3 pts)*: Registro/Login, Perfil, Búsqueda compatible, Chat y Retos/Insignias operando sin errores.
3. **Mejora propia integrada** *(2 pts)*: Algoritmo de compatibilidad porcentual + Modo oscuro morado con `useColorScheme`.
4. **Código y orden en GitHub** *(1 pt)*: Repositorio de `SkillMatc` ordenado en 3 capas (`src/app/`, `src/data/`, `src/lib/`) con `README.md`.
5. **Presentación en video** *(1 pt)*: Video corto (≤ 3 minutos) mostrando el flujo completo y explicando decisiones técnicas.
6. **Bitácora de errores** *(1 pt)*: Registro de fallos reales encontrados durante los 4 Sprints con causa y solución.
7. **Extra (opcional):** Enlace de descarga del **APK generado con EAS Build**.
