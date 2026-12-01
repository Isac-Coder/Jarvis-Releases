# Jarvis — Asistente de voz personal para Android

[![Android CI](https://github.com/Isac-Coder/Jarvis/actions/workflows/android.yml/badge.svg)](https://github.com/Isac-Coder/Jarvis/actions/workflows/android.yml)
[![Release](https://github.com/Isac-Coder/Jarvis/actions/workflows/release.yml/badge.svg)](https://github.com/Isac-Coder/Jarvis/actions/workflows/release.yml)
[![Última versión](https://img.shields.io/github/v/release/Isac-Coder/Jarvis)](https://github.com/Isac-Coder/Jarvis/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)

Jarvis es un asistente de voz y texto que corre en tu teléfono. Escucha de forma continua en segundo plano, entiende comandos en español, ejecuta acciones reales sobre el dispositivo y responde por voz y en pantalla. Funciona **sin internet** para lo esencial; las respuestas libres las genera un modelo en el propio teléfono con **Ollama**, **Nemotron** (vía Ollama), **OpenCode** o **Codex** (CLI en Termux), y la búsqueda web es opcional.

> **Estado actual:** `v0.8.7` · `versionCode 26` · compilación y publicación automáticas en GitHub Actions.

---

## Tabla de contenidos

- [Características principales](#características-principales)
- [Instalación y primeros pasos](#instalación-y-primeros-pasos)
- [Cómo funciona (diagramas)](#cómo-funciona-diagramas)
- [Comandos que entiende](#comandos-que-entiende)
- [Arquitectura](#arquitectura)
- [Stack técnico](#stack-técnico)
- [Compilar desde el código](#compilar-desde-el-código)
- [Interfaz web + build multiplataforma con CMake](#compilar-desde-el-código)
- [Pruebas y verificación](#pruebas-y-verificación)
- [CI/CD y releases](#cicd-y-releases)
- [Evolución del proyecto](#evolución-del-proyecto)
- [Roadmap](#roadmap)
- [Privacidad y seguridad](#privacidad-y-seguridad)
- [Solución de problemas](#solución-de-problemas)

---

## Características principales

| Área | Qué hace |
|---|---|
| **Micrófono bajo control** | Por defecto (`IN_APP`) solo se abre al pulsar «Hablar» dentro de la app: no hay servicio en segundo plano. Si lo eliges explícitamente, puedes usar *siempre activo*, *palabra clave* o *botón en la notificación*. |
| **Interprete instantáneo** | `IntentParser` resuelve horas, alarmas, apps, linterna, volumen, notas, memoria y saludos en milisegundos, sin cargar un modelo. |
| **Instrucciones complejas** | Si la frase tiene varias acciones, un orden o una condición, el modelo activo actúa como *cerebro*: devuelve un `PLAN` validado que se ejecuta paso a paso, o pregunta si falta un dato. Detalles: [docs/CEREBRO.md](docs/CEREBRO.md). |
| **IA en el teléfono** | Cuatro motores: **Ollama** (`llama3.2:3b` en `http://localhost:11434`), **Nemotron** (`nemotron-mini` servido por el mismo Ollama), **OpenCode** y **Codex** (CLI en Termux). Jarvis detecta automáticamente cuáles están instalados y qué modelos tienen, rellena el campo y selecciona el primero disponible. Puedes cambiarlo en *Ajustes → Motor de IA*. Si falta Ollama, el botón **Instalar Ollama/Nemotron** lo instala y descarga el modelo desde Termux; al compilar, una tarea Gradle hace lo mismo en el móvil conectado por ADB. Detalles: [docs/NEMOTRON.md](docs/NEMOTRON.md). |
| **Contexto útil** | Inyecta hábitos aprendidos, rutina por franja horaria, memoria del usuario y resultados web recientes en el prompt. |
| **Internet opcional** | DuckDuckGo + Wikipedia sin API key, con caché de 5 h y registro de latencia para optimizar respuestas. |
| **Rutina aprendida** | Detecta costumbres de las últimas 4 semanas y las muestra en Ajustes; nunca usa texto libre de chats ni notas. |
| **UI electrónica** | Tema neón translúcido, rejilla de circuito, LEDs de estado, tipografía monoespaciada y overlay flotante con la misma paleta. |
| **Auto-actualización** | Descarga el `Jarvis.apk` más reciente de GitHub Releases y lo abre con el instalador del sistema. |
| **Recordatorios y notificaciones** | WorkManager para alarmas, descargas y avisos de versión; canales sin sonido para no molestar. |

---

## Instalación y primeros pasos

1. Descarga el APK firmado desde la [última release](https://github.com/Isac-Coder/Jarvis/releases/latest) (asset **`Jarvis.apk`**).
2. En el teléfono, permite la instalación de fuentes desconocidas cuando Android lo pida.
3. Instala el APK y abre Jarvis.
4. Concede **micrófono** y **notificaciones** cuando se soliciten.
5. (Opcional) En **Ajustes → Voz** elige el modo de activación y descarga el paquete de idioma si el sistema lo ofrece.
6. La forma más rápida de dejarlo todo listo es **Ajustes → Motor de IA → Descargar todos los agentes**: un único script instala Ollama con `llama3.2:3b`, Nemotron (`nemotron-mini`), OpenCode (`opencode/big-pickle`) y Codex (`gpt-6-luna`), arranca `ollama serve` y escribe su progreso en `~/jarvis_agents_setup.log`. Para instalar solo Ollama, pulsa **Instalar Ollama** en el banner de Jarvis: la app ejecuta en Termux `pkg install -y ollama`, deja `ollama serve` corriendo y descarga `llama3.2:3b` (puede tardar varios minutos; Jarvis vigila el estado y actualiza la detección solo). O instálalo a mano con `pkg install -y ollama` + `ollama pull llama3.2:3b`. **OpenCode** en Termux se instala con el paquete nativo `opencode1` del repositorio Hope2333 (`apt install -y opencode1`) y un enlace `$PREFIX/bin/opencode -> $PREFIX/bin/opencode1`; su modelo gratuito `opencode/big-pickle` se configura en `~/.config/opencode/opencode.json` con `"model": "opencode/big-pickle"`. El instalador oficial (`curl -fsSL https://opencode.ai/install | bash`) no arranca en Termux porque necesita glibc. **Codex** (`npm i -g @openai/codex`) requiere además `codex auth login`. Al abrir Jarvis, **Detectar motores** comprueba los binarios, lee los modelos de `~/.config/opencode/opencode.json` y `~/.codex/config.toml`, y consulta `/api/tags` de Ollama (incluidos los modelos con `nemotron` en el nombre). Para usar **Nemotron**, elige ese motor en Ajustes y ejecuta `ollama pull nemotron-mini`; el botón «Instalar Nemotron» hace lo mismo desde la app. Si compilas con `gradle :app:assembleDebug` o `:app:assembleRelease` y hay un móvil conectado por ADB, la tarea `installDeviceModels` teclea la instalación en Termux automáticamente (también puedes lanzarla con `gradle :app:installDeviceModels`). Necesitas Termux de F-Droid/GitHub (el de Play Store no tiene `RUN_COMMAND`), `allow-external-apps = true` en `~/.termux/termux.properties` y el permiso «Run commands in Termux environment» concedido a Jarvis.

También puedes actualizar sin salir de la app: di **«actualiza Jarvis»** o pulsa **Ajustes → Sistema → Actualización de Jarvis → Descargar e instalar**.

### Verificación de integridad

El APK de release se firma con el keystore incluido en el repositorio:

```bash
apksigner verify --print-certs Jarvis.apk
# SHA-256: 179fbfe12fdb974d5845dffbcce0adf5838bda867ee907000e85bf087ae8a4e1
# DN: CN=Jarvis Release, OU=Jarvis, O=Jarvis, L=Unknown, ST=Unknown, C=US
```

---

## Cómo funciona (diagramas)

### Flujo de una petición

```mermaid
flowchart TD
    A["Voz o texto del usuario"] --> B["Reconocedor on-device / campo de texto"]
    B --> C{"IntentParser (reglas en español)"}
    C -->|"Coincide"| D["JarvisAction"]
    C -->|"No coincide"| E["Ollama / Nemotron / OpenCode / Codex en Termux"]
    E --> F["LlmResponseParser (JSON)"]
    F --> D
    D --> G["ActionValidator"]
    G -->|"Válida"| H["ActionExecutor"]
    G -->|"Rechaza"| I["Mensaje de error"]
    H --> J["Respuesta en pantalla"]
    H --> K["TextToSpeech"]
    H --> L["Room / WorkManager / Android API"]
```

El parser por reglas es la vía rápida y determinista. El modelo solo interviene en preguntas libres. **Ni el parser ni el modelo ejecutan nada directamente**: producen una `JarvisAction` que siempre pasa por validación.

### Estados de la interfaz

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LISTENING: micrófono
    LISTENING --> THINKING: comando reconocido
    THINKING --> SPEAKING: respuesta lista
    SPEAKING --> IDLE: TTS termina
    THINKING --> ERROR: fallo / timeout
    ERROR --> IDLE
```

### Escucha (solo si se elige un modo de segundo plano) y auto-actualización

El servicio `WakeWordService` **no se inicia** en el modo predeterminado «Solo dentro de la app»: el micrófono se abre únicamente al pulsar el botón del chat. El diagrama siguiente describe los modos de segundo plano cuando el usuario los selecciona expresamente.

```mermaid
flowchart LR
    S["WakeWordService (FGS)"] --> R["SpeechRecognizer reutilizado"]
    R -->|"Resultado"| O["Overlay flotante"]
    O --> VM["AssistantViewModel"]
    S -->|"Silencio 6–8 s"| B["Reintorno 2 → 4 → 5 s"]
    B --> R
    VM --> U["UpdateInstaller"]
    U --> GH["GitHub Releases / Jarvis.apk"]
    GH --> U
    U --> IS["Instalador del sistema (FileProvider)"]
```

### Pipeline de publicación

```mermaid
flowchart TD
    P["push a main"] --> CI["Android CI: assembleDebug + tests unitarios"]
    P --> REL["Release: assembleRelease + firma + Jarvis.apk"]
    REL --> TAG["GitHub Release vX.Y.Z con notas generadas"]
    CI --> ART["Artefacto del APK debug"]
    TAG --> APP["Jarvis descarga e instala el APK"]
```

---

## Comandos que entiende

| Ejemplo | Resultado |
|---|---|
| «¿Qué hora es?» / «¿Qué fecha es hoy?» | Hora o fecha en `es-CO`, sin modelo |
| «Abre WhatsApp» / «abre la calculadora» | Lanza la app por `PackageManager` |
| «Pon una alarma a las 7:30 de la mañana» | `AlarmClock.ACTION_SET_ALARM` |
| «Recuérdame estudiar a las 7 PM» | Recordatorio con WorkManager |
| «Enciende/apaga la linterna» | `CameraManager.setTorchMode` |
| «Sube/baja el volumen» | `AudioManager.adjustStreamVolume` |
| «Anota comprar leche» | Guarda una nota en Room |
| «Mi nombre es Isaac» / «¿Cómo me llamo?» | Guarda y recupera memoria personal |
| «Actualiza Jarvis» / «descarga el apk» | Descarga el APK y abre el instalador |
| «Dime una historia interesante» | Pasa al LLM, con contexto web opcional |

Si quieres ver todas las acciones que el modelo puede devolver, están en `PromptManager.kt` y `JarvisAction.kt`.

---

## Arquitectura

```text
com.jarvis.assistant/
├── JarvisApp.kt                 Application + AppContainer (DI manual)
├── ui/web/WebUiActivity.kt      interfaz principal (webui HTML+Tailwind+JS en WebView); permisos + arranque
├── ui/web/JarvisBridge.kt       @JavascriptInterface → AssistantViewModel
├── ui/web/WebUiJson.kt          UiState → JSON sin dependencias
├── overlay/JarvisOverlayActivity.kt   UI flotante sobre otras apps (Compose)
├── ui/
│   ├── screens/AssistantViewModel.kt  estado y orquestación
│   └── theme/Theme.kt                 paleta (JarvisTheme/JarvisPalette; overlay Compose)
├── voice/
│   ├── WakeWordService.kt             escucha continua en primer plano
│   ├── SpeechRecognition.kt           reconocedor on-device + fallback
│   ├── SpeechLanguageManager.kt       idioma/descarga del paquete de voz
│   └── BootReceiver.kt                inicia el servicio al encender
├── ai/
│   ├── IntentParser.kt                reglas JVM puras (testeable)
│   ├── PromptManager.kt               prompt + esquema JSON
│   ├── LlmResponseParser.kt           JSON → JarvisAction
│   ├── LocalLLM.kt                    contrato del motor
│   ├── OllamaLLM.kt / NemotronLLM.kt  motores HTTP en localhost:11434
│   ├── TermuxCliLLM.kt                OpenCode/Codex por RUN_COMMAND
│   ├── TermuxBridge.kt                puente con Termux + detección
│   ├── AiEngine.kt                    motores y resultados de detección
│   ├── WebSearch.kt                   DuckDuckGo + Wikipedia
│   ├── WebSearchRepository.kt         caché 5 h + log de latencia
│   └── RoutineAnalyzer.kt / HabitAnalyzer.kt  rutina aprendida
├── actions/
│   ├── JarvisAction.kt                contrato central (sealed interface)
│   ├── ActionValidator.kt             puerta de seguridad
│   ├── ActionExecutor.kt              ejecución y frase de respuesta
│   └── OpenApp/SetAlarm/Flashlight/Volume/NotesAction.kt
├── data/
│   ├── database/AppDatabase.kt        Room: notes, memory, habit, web_search_log
│   ├── repository/Repositories.kt     repositorios de datos
│   └── preferences/SettingsRepository.kt  DataStore de ajustes
├── updates/
│   ├── UpdateChecker.kt               compare de versiones
│   └── UpdateInstaller.kt             descarga APK + FileProvider + instalador
├── workers/                           recordatorios, descargas, revisión de versión
├── speech/TextToSpeech.kt             TTS es-CO con ajustes persistentes
├── security/KeystoreManager.kt        AES-GCM (preparado, sin conectar)
└── cpp/llama_jni.cpp, CMakeLists.txt  inferencia nativa
```

### Decisiones de diseño

- **DI manual:** `AppContainer` crea una única instancia de cada dependencia. Sin Hilt/Dagger.
- **Seguridad:** la IA nunca llama a APIs de Android; solo emite acciones validadas.
- **Rendimiento:** el modelo se precarga una vez en segundo plano; las acciones y la base de datos van a `Dispatchers.IO`; el timeout de 15 s usa `async`/`await` y cancelación JNI atómica para que la UI nunca se quede en «Pensando…».
- **Degradación elegante:** sin red, sin modelo o sin paquete de idioma, Jarvis sigue respondiendo con el parser por reglas o con un mensaje claro.
- **Silencio:** los cuatro canales de notificación se crean sin sonido y los reinicios del reconocedor se espacian para evitar pitidos y parpadeo del micrófono.

---

## Stack técnico

| Componente | Versión / detalle |
|---|---|
| Kotlin | 2.1.20 |
| Android Gradle Plugin | 9.0.0 |
| Gradle wrapper | 9.1.0 |
| KSP | 2.1.20-1.0.31 |
| JDK | 17 |
| Compose BOM | 2024.12.01 + Material 3 |
| Room | 2.8.5 |
| WorkManager | 2.10.0 |
| DataStore Preferences | 1.1.1 |
| Coroutines | 1.9.0 |
| Motores de IA | Ollama (`/api/chat` HTTP) · Nemotron (mismo Ollama) · OpenCode CLI · Codex CLI, todos en Termux |
| Modo cerebro | `ComplexInstructionDetector` → modelo activo → `Plan` / `Clarify` → validación por paso → ejecución ordenada |
| Modelo por defecto | `llama3.2:3b` (Ollama) y `nemotron-mini` (Nemotron); los CLI se detectan de su configuración |
| minSdk / targetSdk / compileSdk | 26 / 35 / 35 |
| Tests | JUnit 4.13.2 (JVM puro) |

---

## Compilar desde el código

Las versiones oficiales **se compilan en GitHub Actions**, no en local. Para desarrollar:

```bash
# Requisitos: Android Studio Ladybug+, JDK 17, Android SDK 35
./gradlew assembleDebug          # APK de depuración
./gradlew testDebugUnitTest      # tests unitarios
./gradlew assembleRelease        # APK firmado con app/release.keystore
```

El APK de release se genera en `app/build/outputs/apk/release/app-release.apk` y el workflow lo copia como `Jarvis.apk` antes de publicarlo.

> **Convención de versión:** para cambios pequeños se incrementa solo el último dígito (`0.7.5` → `0.7.6`) y `versionCode` sube de uno en uno.

### Interfaz web + build multiplataforma con CMake (v0.9.0)

La interfaz principal es **web** (**HTML + Tailwind CSS + JavaScript vanilla**, sin frameworks) en `webui/`, renderizada en Android con un `WebView` + puente `JarvisBridge` al `AssistantViewModel`; la UI Compose clásica sigue disponible. Detalles: [docs/WEB_UI.md](docs/WEB_UI.md).

```bash
# Cualquier sistema (Linux / Windows / macOS) con CMake ≥ 3.16 + compilador C++17:
cmake -B build -S .
cmake --build build
cmake --install build --prefix dist
# servidor web standalone:
./dist/bin/jarvis-ui-server --port 8777 --root dist/share/jarvis/webui

# Solo la webui con Node:
cd webui && npm install && npm run build && npm run serve

# Android orquestado por CMake (JDK 17 + Android SDK):
cmake -B build -S . -DJARVIS_BUILD_ANDROID=ON -DJARVIS_ANDROID_TASK=assembleRelease
cmake --build build --target jarvis-android
```

Build Android directo sin CMake: `./gradlew assembleDebug` (Linux/macOS) o `gradlew.bat assembleDebug` (Windows). Detalles: [docs/BUILD_CMAKE.md](docs/BUILD_CMAKE.md).

---

## Pruebas y verificación

**Unitarias (sin dispositivo):**

| Suite | Casos | Cubre |
|---|---|---|
| `IntentParserTest` | 18 | Comandos por reglas, incluida la actualización |
| `SpeechLanguageSelectorTest` | 7 | Selección de idioma/paquete offline |
| `WakeWordMatcherTest` | 5 | Frase de activación |

```bash
./gradlew testDebugUnitTest
```

**Verificación en dispositivo (ADB):**

```bash
adb devices
adb install -r Jarvis.apk
adb shell dumpsys package com.jarvis.assistant | grep versionName
apksigner verify --print-certs Jarvis.apk
adb logcat | grep -E 'JarvisWebCache|JarvisUpdate'
```

Comprobaciones habituales: servicio en primer plano activo, permisos concedidos, latencia de «qué hora es» (~0,6 s), respuesta libre con tope de ~15–17 s, caché web reutilizándose antes de 5 h, rutina visible en Ajustes y canales de notificación silenciosos.

---

## CI/CD y releases

| Workflow | Archivo | Disparador | Resultado |
|---|---|---|---|
| **Android CI** | `.github/workflows/android.yml` | `push` / PR a `main` | `assembleDebug`, tests unitarios y artefacto |
| **Release** | `.github/workflows/release.yml` | `push` a `main` | `assembleRelease`, firma estable y GitHub Release `vX.Y.Z` con `Jarvis.apk` |

El workflow de Release lee `versionName` de `app/build.gradle.kts`, genera las notas automáticamente y marca la release como *latest*. La firma fija evita que el `debug.keystore` efímero del runner impida actualizar la app entre versiones.

---

## Evolución del proyecto

### Línea de tiempo

```mermaid
timeline
    title Hitos de Jarvis
    v0.6.x : Base offline y motor : TTS y acciones : Wake word y firma estable : Optimización de latencia
    v0.6.6 : Interfaz translúcida y timeout sobre la carga
    v0.6.7 : Timeout que cancela la generación JNI
    v0.6.8 : Micrófono siempre activo por defecto
    v0.6.9 : Acceso web opcional con límite de 3 s
    v0.7.0 : Interfaz electrónica y ajustes rediseñados
    v0.7.1 : Caché web de 5 h con log de latencia
    v0.7.2 : Rutina aprendida e inyectada al prompt
    v0.7.3 : Corrección de compilación en CI/Release
    v0.7.4 : Auto-actualización desde la app
    v0.7.5 : Notificaciones sin sonido y menos reinicios del micrófono
    v0.7.6 : Micrófono solo dentro de la app por defecto; README del proyecto
    v0.8.0 : Ollama con llama3.2:3b como único motor; sin llama.cpp ni GGUF
    v0.8.1 : OpenCode y Codex por CLI en Termux; detección automática de motores y modelos
    v0.8.2 : Jarvis instala Ollama y llama3.2:3b desde Termux; tarea Gradle que lo hace al compilar
    v0.8.3 : Avisos rehidratados al volver a la app; notificaciones que se descartan al tocarlas
    v0.8.4 : RUN_COMMAND usa startForegroundService; diagnóstico de modelos en el dispositivo
    v0.8.5 : corregida la lectura del código de salida de Termux (exitCode) en la detección
    v0.8.6 : detección más tolerante a la lentitud de Termux; se conserva el último estado válido si falla
    v0.8.7 : micrófono dentro del campo de texto y botón de enviar fuera, a la derecha; OpenCode nativo en Termux con modelo opencode/big-pickle
    v0.8.8 : Nemotron (nemotron-mini) como cuarto motor servido por Ollama; detección, instalación y guía específicas
    v0.8.9 : modo cerebro: el modelo analiza instrucciones complejas y devuelve planes validados que se ejecutan en orden
    v0.8.10 : corregido el test unitario del modo cerebro; CI de tests en verde
```

### Detalle por versión

| Versión | Avance principal |
|---|---|
| **0.6.0** | Qwen2.5-1.5B sustituye a Phi-3 (2,2 GB → 1,1 GB); selector de modelo local/API externa; detección y descarga automática del paquete de idioma; `DownloadWorker` con WorkManager. |
| **0.6.1** | Fix de `WakeWordMatcher` (`\Q...\E` no soportado por ICU); reconocedor reutilizado; firma de release estable. |
| **0.6.2** | Retroceso exponencial en los silencios para reducir el parpadeo del micrófono; verificado 60 s sin crashes. |
| **0.6.3** | `IntentParser` por delante del LLM; una sola instancia del modelo; acciones fuera del hilo principal. |
| **0.6.4** | Contexto 2048, batch 256 y 48 tokens para acelerar preguntas libres. |
| **0.6.5** | Cancelación real de la generación JNI; vuelta a 4–6 hilos tras medir 108 s con 4 hilos. |
| **0.6.6** | UI translúcida y timeout también durante la carga del GGUF. |
| **0.6.7** | El motor corre en `async` propio y el timeout con `await()` devuelve el control aunque `withContext` no lo hiciera. |
| **0.6.8** | «Escuchar siempre» pasa a ser el modo por defecto, con migración única desde los modos anteriores. |
| **0.6.9** | Búsqueda web con DuckDuckGo/Wikipedia, toggle en Ajustes y 3 s descontados del timeout total. |
| **0.7.0** | Paleta neón, rejilla de circuito, LEDs y ajustes seccionados (01/02/03). |
| **0.7.1** | `web_search_log` con caché de 5 h, duración, reutilizaciones y limpieza a 30 días. |
| **0.7.2** | Hábitos de 4 semanas → rutina visible y contexto extra en el prompt. |
| **0.7.3** | Corrección de `async` sin `CoroutineScope` e import de `Modifier.border`; CI y Release en verde. |
| **0.7.4** | Descarga del APK desde GitHub + instalador del sistema vía `FileProvider`; tarjeta de actualización. |
| **0.7.5** | Canales de notificación recreados sin sonido; silencios 6–8 s y reintorno 2 → 4 → 5 s. |
| **0.7.6** | Modo `IN_APP` predeterminado: sin servicio de escucha en segundo plano; el micrófono solo se abre con el botón del chat. README completo y Release con `overwrite_files`. |
| **0.8.0** | Ollama con `llama3.2:3b` como único motor (`/api/chat` en `localhost:11434`); eliminados llama.cpp/JNI, el GGUF Qwen2.5 y la API externa; HTTP permitido solo para localhost. |
| **0.8.1** | OpenCode y Codex como motores alternativos ejecutados por CLI en Termux; resultados recogidos con `RUN_COMMAND_PENDING_INTENT`; autodetección de binarios/modelos y selección automática del motor disponible. |
| **0.8.2** | Instalación automática de Ollama + `llama3.2:3b` desde el botón «Instalar Ollama» (script en Termux con seguimiento de estado) y tarea Gradle `installDeviceModels`, finalizer de `assembleDebug`/`assembleRelease`, que lo instala en el móvil conectado por ADB. |
| **0.8.3** | Todos los avisos de la UI se rehidratan al volver al primer plano (permisos, motor de IA y paquete de voz); los recordatorios y avisos de actualización se cancelan solos al tocarlos. |
| **0.8.4** | Corrección de `Background start not allowed` al enviar órdenes a Termux (`startForegroundService`); diagnóstico de motores/modelos en dispositivo real. |
| **0.8.5** | La detección lee el código de salida de Termux desde `exitCode` (antes `exit_code`), lo que hacía que Codex/OpenCode aparecieran como «No encontrado» con el error «código -1». |
| **0.8.6** | Espera de detección ampliada a 25 s y conservación del último estado válido si Termux no responde temporalmente. |
| **0.8.7** | Barra de mensajes con el micrófono como icono dentro del campo y el botón de enviar como botón principal a la derecha. En el móvil se instaló OpenCode nativo para Termux (`opencode1` + enlace `opencode`) y se configuró su modelo gratuito `opencode/big-pickle`. |
| **0.8.8** | Nemotron de NVIDIA como cuarto motor (`nemotron-mini` servido por el Ollama local): `NemotronLLM`, detección de modelos `nemotron`, instalación/guía dedicadas y timeout de 15 s. |
| **0.8.9** | Modo cerebro para instrucciones complejas: el modelo devuelve un `PLAN` (o `CLARIFY`) que se valida paso a paso y se ejecuta en orden con los cuatro motores. Timeout de 30 s al planificar en HTTP. |
| **0.8.10** | Corrección del test unitario `conditionalIsComplex`; ambos workflows de GitHub Actions en verde. |
| **0.8.11** | Botón «Descargar todos los agentes» en Ajustes: instala en Termux Ollama con su modelo, Nemotron, OpenCode y Codex con una sola orden; progreso en `~/jarvis_agents_setup.log`. |
| **0.8.12** | La búsqueda de versiones consulta el repo público `Isac-Coder/Jarvis-Releases` (solo APK), ya que el repo de código es privado; el workflow publica en ambos. |
| **0.8.13** | Avisos dinámicos estilo Orion Store y UI más cómoda: vibración al interactuar, ajustes animados, Enter para enviar, controles de 56 dp y copia de mensajes pulsando prolongadamente. |
| **0.8.14** | «Copiar comandos» copia solo los comandos de la guía (uno por línea) y cada paso permite copiar el suyo individualmente. |
| **0.8.15** | Corrección de compilación del build anterior. |
| **0.8.16** | El motor elegido se conserva tras detectar/actualizar; «Descargar todos los agentes» instala solo lo que falta. |
| **0.8.17** | Notificación con el estado y porcentaje de las descargas de modelos mientras Termux instala los agentes. |
| **0.8.18** | Interfaz estilo Orion Store: cabecera hero holográfica, categorías navegables, tarjetas segmentadas y paleta indigo/lima. |
| **0.8.19** | La notificación de descargas muestra el modelo exacto que se está bajando y su porcentaje real. |
| **0.8.20** | Si un motor no conecta, Jarvis arranca su servidor en Termux y reintenta; instala `node` y `curl` al iniciar solo si faltan o están rotos. |
| **0.8.21** | Ollama/Nemotron muestran «instalado en Termux, servidor caído» en vez de «no instalado», y el motor elegido nunca se sobrescribe al detectar. |
| **0.8.22** | Interfaz cálida estilo Claude (marfil y terracota), mensajes copiables y reenviables, voz al responder desactivable y ajustes —incluidos los modelos escritos a mano— que se conservan al reabrir la app. |
| **0.8.23** | Botón «Instalar versión» cuando el APK ya se descargó: no vuelve a descargarlo y sigue disponible tras cerrar la app. |

---

## Roadmap

- [x] Pipeline voz → parse/planificación → validar → ejecutar → TTS
- [x] Ollama / Nemotron / OpenCode / Codex en el teléfono con detección automática de motores y modelos
- [x] Instrucciones complejas analizadas por el modelo (`PLAN` / `CLARIFY`) con ejecución ordenada
- [x] Búsqueda web con caché y métricas
- [x] Aprendizaje de rutina sin exponer texto privado
- [x] Auto-actualización desde la app
- [ ] Voz offline propia (Whisper.cpp / Vosk) para no depender del reconocedor del sistema
- [ ] Wake word con detector ligero (openWakeWord / Porcupine)
- [ ] Cifrar notas y memoria conectando `KeystoreManager`
- [ ] Recordatorios exactos con `AlarmManager.setExactAndAllowWhileIdle`
- [ ] Pantalla para ver/editar notas, memoria y recordatorios

---

## Referencia de diseño visual

Ideas de **Envato Elements — kits UX/UI `chat+app` + Figma + landscape** (`https://elements.envato.com/es/graphic-templates/ux-and-ui-kits/chat+app/compatible-with-figma/orientation-landscape`); no se copian assets. Detalles: [docs/DESIGN_REFERENCES.md](docs/DESIGN_REFERENCES.md).

## Privacidad y seguridad

- El texto libre de conversaciones y notas **nunca** se usa para construir la rutina; solo acciones concretas (apps, alarmas, hora, linterna, volumen).
- `KeystoreManager` implementa AES-256-GCM, pero **aún no está conectado**: notas y memoria se guardan sin cifrar en Room.
- La app no solicita permisos de ubicación, contactos ni SMS.
- La búsqueda web se puede desactivar desde **Ajustes → Voz**; sin ella, Jarvis funciona sin red.
- El APK se firma con una clave estable incluida en el repositorio (huella SHA-256 indicada arriba).

---

## Solución de problemas

| Síntoma | Causa / solución |
|---|---|
| El teléfono pita al actualizarse la notificación | Ocurre en versiones anteriores a `0.7.5`: el canal `jarvis_wake` tenía sonido. Actualiza; los canales nuevos son silenciosos. |
| El micrófono se enciende y apaga seguido | Desde `0.7.6` el modo predeterminado es «Solo dentro de la app» y no hay escucha en segundo plano. Si sigue ocurriendo, comprueba en **Ajustes → Voz** que no tengas seleccionado «Siempre activo» o «Palabra clave». |
| «Pensando…» demasiado tiempo | Ollama/Nemotron tienen ~15 s; OpenCode/Codex (CLI en Termux) hasta 90 s. Comprueba en **Ajustes → Motor de IA** que el motor detectado esté «Listo» y que su modelo exista. |
| Jarvis no puede arrancar los motores | Necesitas Termux con `allow-external-apps = true` en `~/.termux/termux.properties` y el permiso «Run commands in Termux environment» concedido a Jarvis (Ajustes de Android → Apps → Jarvis → Permisos adicionales). Pulsa **Ver pasos** en el banner del motor. |
| Termux se cierra al abrirlo en Android 16 | Usa **Termux v0.118.3** GitHub arm64 (incluye el fix de `hiddenapibypass` para Android 16 QPR1); el APK verificado está en `apk/` y los detalles en [docs/NEMOTRON.md](docs/NEMOTRON.md). Si vienes de F-Droid, desinstala antes por diferencia de firma. |
| La instalación del modelo no termina | `ollama pull llama3.2:3b` descarga ~2 GB y `ollama pull nemotron-mini` ~2,7 GB; revisa la terminal de Termux y pulsa **Detectar motores** cuando termine. La comprobación automática de Jarvis espera hasta 6 minutos. |
| No detecta el modelo de OpenCode/Codex | Jarvis lee `~/.config/opencode/opencode.json` y `~/.codex/config.toml`. Si usas otro proveedor o ruta, escribe el modelo a mano en **Ajustes → Motor de IA**. |
| No permite instalar el APK | Activa «Instalar apps desconocidas» para Jarvis cuando el sistema lo pida; la app abre los ajustes automáticamente. |
| No hay resultados web | Sin conexión o búsqueda desactivada; Jarvis responde igual con el modelo o el parser. |
| Falló la actualización automática | Revisa `adb logcat | grep JarvisUpdate` y descarga el APK manualmente desde la release. |

---

## Licencia y contribución

Las respuestas libres usan el motor que elijas, ejecutado en el propio teléfono: **Llama 3.2 3B** con Ollama, **Nemotron-Mini 4B** con Nemotron (familia oficial [NVIDIA-NeMo/Nemotron](https://github.com/NVIDIA-NeMo/Nemotron)) o el modelo que configures en OpenCode/Codex (la licencia depende del modelo y del proveedor que aceptes al instalarlo). El código de la aplicación se publica en este repositorio; abre un *issue* o *pull request* para proponer mejoras. Para cambios pequeños, recuerda subir solo el último dígito de la versión e incrementar `versionCode`.
