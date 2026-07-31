# Botón Rojo móvil

Aplicación demostrativa, sin backend, preparada para iOS, Android y navegador móvil.

## Probar inmediatamente

Requiere Node.js 20 o superior:

```powershell
npm start
```

Abre `http://localhost:4173`. Desde otro celular en la misma red, usa la IP local de la computadora, por ejemplo `http://192.168.1.20:4173`.

La sesión y los cambios simulados se guardan únicamente en el dispositivo mediante `localStorage`.

## Instalar como aplicación web

Una vez publicada en HTTPS:

- Android/Chrome: menú > **Agregar a pantalla principal**.
- iPhone/Safari: compartir > **Agregar a inicio**.

La aplicación incluye manifiesto, iconos y caché para abrirse como PWA.

## Generar proyectos nativos

```powershell
npm install
npx cap add android
npx cap sync android
npm run android
```

Para iOS, ejecuta en macOS con Xcode:

```bash
npm install
npx cap add ios
npx cap sync ios
npm run ios
```

## Recorrido de demostración

En la cabecera puede cambiarse el perfil:

1. **Ciudadano**: inicio, SOS, seguimiento, historial, perfil y escaneo de conductor.
2. **Operador**: central, bandeja de alertas, mapa y cuenta.
3. **Supervisor**: resumen, auditoría, reportes y usuarios.
4. **Unidad**: servicio asignado, ruta, evidencias y perfil de unidad.

Todos los botones, cambios de estado, formularios, alertas y datos son simulados.
