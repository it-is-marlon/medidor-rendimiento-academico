# Medidor de rendimiento académico

Aplicación web para registrar y seguir el rendimiento académico de estudiantes, con paneles para administración, docentes y apoderados.

![Estado](https://img.shields.io/badge/estado-mantenimiento-yellow)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-React%2019-61DAFB)
![Vite](https://img.shields.io/badge/build-Vite%208-646CFF)

## Estado del proyecto

**Mantenimiento.** Proyecto académico funcional sin desarrollo activo. En la versión 0.2.0 se migró de Create React App (abandonado) a Vite y la configuración de Firebase pasó a variables de entorno. No hay despliegue público activo.

## Características

- Inicio de sesión con Firebase Authentication, verificación de correo y recuperación de contraseña.
- Tres roles con su propio panel: `administrador`, `docente` y `apoderado`; el administrador gestiona usuarios y sus roles.
- Gestión de estudiantes y cursos; alta individual e importación de estudiantes desde CSV (con plantilla descargable).
- Registro, edición y eliminación de calificaciones y observaciones por estudiante.
- Gráficos de evolución y comparación con Chart.js.
- Vista del apoderado con el progreso de sus hijos.

## Stack

| Componente | Versión |
|---|---|
| React / React DOM | 19.3.1 |
| React Router | 7.18.7 |
| Firebase (Auth, Firestore) | 12.19.0 |
| Chart.js / react-chartjs-2 | 4.6.2 / 5.3.1 |
| Vite / @vitejs/plugin-react | 8.4.0 / 6.3.0 |
| Node.js | 20.19 o superior (probado con 22) |

## Requisitos

- Node.js 20.19+ y npm.
- Un proyecto de Firebase con Authentication (correo y contraseña) y Cloud Firestore.

## Instalación

```bash
npm install
cp .env.example .env.local
```

### Configurar Firebase

1. En la [consola de Firebase](https://console.firebase.google.com/), cree un proyecto (o use uno existente).
2. Habilite **Authentication > Método de acceso > Correo electrónico/contraseña**.
3. Cree una base de datos de **Cloud Firestore**.
4. En **Configuración del proyecto > Tus apps**, registre una app web y copie los valores del objeto `firebaseConfig`.
5. Complete `.env.local` con esos valores:

| Variable | Campo de `firebaseConfig` |
|---|---|
| `VITE_FIREBASE_API_KEY` | `apiKey` |
| `VITE_FIREBASE_AUTH_DOMAIN` | `authDomain` |
| `VITE_FIREBASE_PROJECT_ID` | `projectId` |
| `VITE_FIREBASE_STORAGE_BUCKET` | `storageBucket` |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | `messagingSenderId` |
| `VITE_FIREBASE_APP_ID` | `appId` |
| `VITE_APP_DATA_ID` (opcional) | Prefijo de datos en Firestore; si se omite, se usa `appId` |

`.env.local` está en `.gitignore`; no suba claves al repositorio.

Los datos se guardan bajo `artifacts/{VITE_APP_DATA_ID}/`: perfiles en `users/{uid}/profile/data` y estudiantes, cursos y registros en `public/data/`. Ajuste las reglas de seguridad de Firestore a estos caminos antes de publicar.

## Uso

```bash
npm run dev       # servidor de desarrollo en http://localhost:3000
npm run build     # compilación de producción en build/
npm run preview   # sirve la compilación localmente
```

Despliegue opcional en Firebase Hosting (configurado en `firebase.json` con la carpeta `build/`):

```bash
npx firebase-tools deploy --only hosting
```

## Estructura del proyecto

```
index.html                 Punto de entrada de Vite
vite.config.js
src/
  main.jsx                 Montaje de React
  App.jsx                  Rutas por rol
  pages/                   Login y paneles (administrador, docente, apoderado, gestión de estudiantes)
  components/              admin, auth, charts, modals, student
  hooks/                   useAuth, useStudents, useRecords, useParentData
  services/                firebaseConfig (variables VITE_*), authService, firestoreService
public/                    Íconos y manifest
.env.example               Plantilla de variables de entorno
```

## Limitaciones conocidas

- No hay pruebas automatizadas: la prueba de ejemplo de Create React App se eliminó en la migración porque no correspondía a la aplicación.
- `package.json` fuerza `@grpc/grpc-js` ^1.14.7 con `overrides` porque Firebase 12 arrastra una versión con avisos de seguridad (solo se usa en Node, no en el navegador).
- El paquete principal pesa ~1 MB minificado (sin división de código).
- No hay reglas de seguridad de Firestore versionadas en el repositorio.
- Sin despliegue público activo (el sitio de Firebase Hosting devuelve 404).

## Autor

Marlon Torres Espinoza ([@mrln-trrs](https://github.com/mrln-trrs)).

## Licencia

Distribuido bajo la licencia MIT. Consulte [LICENSE](LICENSE).
