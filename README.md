# Mi Ruta

Aplicación móvil de transporte público desarrollada en equipo con Flutter y Firebase. Conecta a pasajeros, choferes, tickeadores, dirigentes y administradores.

## Funcionalidades
- **Pasajeros:** búsqueda de líneas y paradas cercanas, planificación de viajes, pago con QR, billetera, recargas y beneficios
- **Choferes:** solicitud de alta, servicio en tiempo real, unidades, ingresos y calificaciones
- **Tickeadores:** registro de operaciones, revisión de recargas y reportes
- **Dirigentes:** asignación de rutas, aprobación de choferes, tarifas y reclamos
- **Administradores:** usuarios, permisos, rutas, beneficios y reportes operativos

## Mi aporte
- Flujos por perfil (pasajero, chofer, dirigente y administrador) y su navegación
- Flujo de solicitud de chofer hasta su aprobación
- Flujo del tickeador y reportes
- Correcciones en beneficios, pagos y ubicación en tiempo real
- Integración de ramas del equipo y resolución de conflictos
- Reglas e índices de Firestore desde la línea de comandos

## Tecnologías
Flutter · Dart · BLoC · Arquitectura por capas · Firebase (Auth, Firestore, Storage) · Google Maps · GTFS · SQLite

## Ejecución local
Crea tu propio proyecto de Firebase, configura tus claves en un archivo `.env` y ejecuta:

```bash
flutter pub get
flutter run
```

## Equipo
Proyecto colaborativo; el historial de commits conserva la autoría de cada integrante. El repositorio no incluye claves ni datos reales.
