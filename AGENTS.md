# AGENTS.md · Banco Andino · Billetera

Reglas para los agentes de IA que trabajen en este proyecto (Gemini Agent Mode en Android Studio, Claude Code, Codex). Gemini lo lee en cada consulta; se sube a Git para que todo el equipo comparta las reglas.

## Qué es

Billetera del banco simulado del caso 14: el remitente paga sus envíos y el destinatario paga la contraentrega escaneando el QR; también recibe las liquidaciones y el desembolso de Mi crédito.

## Arquitectura (no se cambia sin aprobación)

- Kotlin + Jetpack Compose + Material 3, patrón **MVVM**:
  `ui/screens` → `viewmodel` → `data/repository` → `data/local` (Room) y `data/remote` (Retrofit).
- Dependencias creadas a mano en `di/AppContainer.kt` (sin Hilt).
- La app **solo habla con la API** (`https://app-api-rutalog.vercel.app`). Nunca se conecta directo a la base de datos.
- Habla solo con las rutas `/banco` de la API de RutaLog. Las operaciones de dinero se confirman en la API, nunca en la app.

## Reglas para el agente

1. Antes de editar, **muestra el plan** y la lista de archivos que vas a tocar. No edites sin preguntar.
2. Nombres de clases, funciones, variables y textos de pantalla **en español**, como el resto del código.
3. No cambies la arquitectura MVVM, no agregues librerías y no cambies versiones de Gradle sin preguntar.
4. La URL de la API no se escribe en el código: se pasa al compilar con `-PurlApi=http://...` (pruebas en la PC).
5. Nunca leas ni copies claves: `local.properties`, keystore, `.env`, `google-services.json` (ver `.aiexclude`).
6. Una tarea está terminada solo si **compila y pasan todos los tests**.
7. Commits: una sola línea de título en español, sin cuerpo.

## Compilar y probar

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest
```

## Valores de control

Si un cambio altera alguno de estos resultados, el cambio está mal:

- `Formato.codigoDeCobro("BANCOANDINO:QR-1A2B3C4D5E")` = `"QR-1A2B3C4D5E"` (también con espacios o minúsculas).
- `Formato.soles(3450.0)` = `"S/ 3,450.00"`; `Formato.soles(-85.5, conSigno = true)` = `"- S/ 85.50"`.
