# RenApp - Frontend Client

Aplicación cliente multiplataforma de **RenApp**, desarrollada en **Flutter** para el registro diario de diálisis peritoneal domiciliaria por parte de pacientes y el seguimiento clínico longitudinal por parte de médicos nefrólogos.

## Tecnologías principales

- **Framework:** Flutter & Dart (`^3.10.7`), Material Design 3
- **Gestión de estado y navegación:** Riverpod (`flutter_riverpod`) y GoRouter (`go_router`)
- **Autenticación y red:** Supabase Auth (`supabase_flutter`) + Dio (`dio`) con inyección de Bearer Token
- **Visualización clínica:** Syncfusion Flutter Charts (`syncfusion_flutter_charts`)
- **Reportes PDF:** `pdf`, `share_plus`, `open_filex`, `path_provider`

## Estructura del proyecto

```text
lib/
├── core/             # Configuración (AppConfig), red (Dio), tema, router, utilidades y widgets compartidos
└── features/
    ├── auth/         # Login, registro y ruteo protegido por rol (SessionGate)
    ├── doctors/      # Panel clínico, pacientes vinculados, gráficos analíticos y observaciones
    ├── invitations/  # Gestión de invitaciones consentidas médico-paciente
    ├── patients/     # Home de paciente, perfil y concentraciones personalizadas
    ├── reports/      # Generación de reportes PDF (mensual y por rango personalizado)
    └── sessions/     # Registro y listado de intercambios diarios, balances y ultrafiltración
```

## Configuración y ejecución local

### Prerrequisitos
- Flutter SDK instalado (canal estable).

### Variables en tiempo de compilación (`--dart-define`)
En `lib/core/config/app_config.dart` se configuran mediante `--dart-define`:
- `API_BASE_URL`: URL del backend (por ejemplo `http://localhost:8081` para desarrollo local).
- `SUPABASE_URL`: URL del proyecto Supabase Auth.
- `SUPABASE_ANON_KEY`: clave pública (*publishable*) de Supabase Auth.

### Ejecutar localmente
```bash
cd frontend
flutter pub get

# Aplicación Web contra backend local:
flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8081

# O mediante servidor web local:
flutter run -d web-server --web-port 3001 --dart-define=API_BASE_URL=http://localhost:8081
```

### Ejecutar pruebas y análisis estático
```bash
cd frontend
flutter analyze
flutter test
```

### Compilación de artefactos
```bash
# Android APK
flutter build apk --dart-define=API_BASE_URL=https://tu-backend-api.com

# Aplicación Web
flutter build web --release --dart-define=API_BASE_URL=https://tu-backend-api.com
```

## Documentación relacionada

- [Frontend Flutter](../docs/arquitectura/Frontend%20Flutter.md)
- [Evaluación de usabilidad](../docs/evaluacion/Evaluacion%20de%20usabilidad.md)
