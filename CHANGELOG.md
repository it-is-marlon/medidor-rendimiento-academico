# Registro de cambios

Todos los cambios relevantes de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

## [0.2.0] - 2026-11-26

### Cambiado

- Migración de Create React App (`react-scripts`, abandonado) a Vite 8: `index.html` en la raíz y punto de entrada `src/main.jsx`. La salida sigue en `build/` para Firebase Hosting.
- La configuración de Firebase se lee de variables `VITE_FIREBASE_*` (`src/services/firebaseConfig.js` ahora está versionado y no contiene claves; plantilla en `.env.example`).
- Dependencias: react-router-dom 7.18.7, firebase 12.19.0, React 19.3.1; `@grpc/grpc-js` forzado a ^1.14.7.
- README en español con la configuración de Firebase; licencia MIT.

### Eliminado

- `react-scripts`, `web-vitals`, `reportWebVitals.js` y la prueba de ejemplo de CRA (`App.test.js`, `setupTests.js`) con sus dependencias de Testing Library.

### Seguridad

- Se eliminan las 157 alertas de Dependabot asociadas al árbol de CRA y a versiones antiguas de react-router y grpc-js (`npm audit`: 0 vulnerabilidades).

## [0.1.0] - 2025-09-27

### Añadido

- Primera versión con Create React App: login con verificación de correo, paneles de administrador, docente y apoderado, gestión e importación de estudiantes, registros y gráficos.

[0.2.0]: https://github.com/mrln-trrs/medidor-rendimiento-academico/compare/55f8982...v0.2.0
[0.1.0]: https://github.com/mrln-trrs/medidor-rendimiento-academico/tree/55f8982
