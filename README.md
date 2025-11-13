# 🏆 Torneo de Ajedrez - Sistema de Base de Datos

**Método Caso No. 2** - Basado en la Unidad Dos de Bases de Datos

---

## 📋 Descripción del Proyecto

Sistema integral de base de datos para la gestión de un torneo de ajedrez. Permite registrar jugadores, programar partidas, gestionar participaciones e inscripciones, así como generar reportes y estadísticas de la competencia.

### Características Principales

- ✅ Registro y gestión de jugadores
- ✅ Programación y control de partidas
- ✅ Inscripción y confirmación de participaciones
- ✅ Tracking de resultados de partidas
- ✅ Reportes y estadísticas del torneo
- ✅ Vistas para análisis rápido de datos
- ✅ Procedimientos almacenados para operaciones complejas
- ✅ Índices optimizados para mejor rendimiento

---

## 🗄️ Estructura de Base de Datos

### Diagrama Entidad-Relación

![Diagrama EDR](./Docs/Diagrama_EDR.png)

### Tablas Principales

#### 1. **Jugador**
Almacena información de los participantes del torneo.
- **JugadorID** (PK): Identificador único
- **Nombre**: Nombre del jugador
- **Apellido**: Apellido del jugador
- **Edad**: Edad del participante
- **NivelHabilidad**: Nivel de juego (ej: Principiante, Intermedio, Avanzado)
- **Email**: Correo electrónico (único)

#### 2. **Partida**
Registro de todas las partidas programadas del torneo.
- **PartidaID** (PK): Identificador único
- **Fecha**: Fecha de la partida
- **Hora**: Hora de la partida
- **Ronda**: Número de ronda
- **Estado**: Estado de la partida (Programada, En juego, Finalizada)

#### 3. **Participacion**
Tabla de relación que vincula jugadores con partidas y registra resultados.
- **ParticipacionID** (PK): Identificador único
- **PartidaID** (FK): Referencia a la partida
- **JugadorID** (FK): Referencia al jugador
- **Resultado**: Resultado de la participación (Victoria, Derrota, Empate)

#### 4. **Inscripcion**
Gestiona las inscripciones de jugadores al torneo.
- **InscripcionID** (PK): Identificador único
- **JugadorID** (FK): Referencia al jugador
- **FechaInscripcion**: Fecha de inscripción
- **ConfirmacionParticipacion**: Estado de confirmación (Sí/No)

---

## 📂 Estructura de Carpetas del Proyecto

```
Torneo-de-Ajedrez/
├── README.md                          # Este archivo
├── Docs/
│   ├── Diagrama_EDR.png              # Diagrama Entidad-Relación
│   ├── Capturas/                     # Capturas de pantalla de la interfaz
│   │   ├── Vistas/                   # Screenshots de vistas SQL
│   │   ├── Funciones/                # Demostraciones de funciones
│   │   ├── Procedimientos/           # Ejecución de procedimientos
│   │   ├── Indices/                  # Configuración de índices
│   │   ├── Tablas/                   # Estructura de tablas
│   │   ├── Comprobaciones/           # Pruebas y validaciones
│   │   └── Datos de Prueba/          # Inserciones de datos de prueba
│   └── Compilaciones/                # Resultados de comprobaciones
└── SQL/
    ├── Tablas/                       # Scripts de creación de tablas
    │   ├── Jugador
    │   ├── Partida
    │   ├── Participacion
    │   └── Inscripcion
    ├── Vistas/                       # Scripts de vistas SQL
    │   ├── VistaDetallePartidas
    │   ├── VistaEstadisticasInscripcion
    │   ├── VistaJugadoresConfirmados
    │   └── VistaPartidasPorJugador
    ├── Funciones/                    # Funciones almacenadas
    │   ├── ContarParticipantesConfirmados
    │   ├── EstaConfirmado
    │   ├── TotalJugadoresEnPartida
    │   ├── TotalPartidasPorJugador
    │   └── UltimaPartidaPorJugador
    ├── Procedimientos/               # Procedimientos almacenados
    │   ├── AgregarJugadorAPartida
    │   ├── ConfirmarParticipacion
    │   ├── EliminarInscripcionesNoConfirmadas
    │   ├── RegistrarPartida
    │   └── ReporteParticipacionPorJugador
    ├── Indices/                      # Scripts de índices
    │   ├── IX_Inscripcion_Confirmacion
    │   ├── IX_Jugador_Email
    │   ├── IX_Participacion_Jugador
    │   ├── IX_Participacion_Partida
    │   └── IX_Partida_FechaHora
    ├── Datos de prueba/              # Scripts de inserción de datos
    │   ├── AgregarDatosaInscripcion
    │   ├── AgregarDatosaJugador
    │   ├── AgregarDatosaParticipacion
    │   └── AgregarDatosaPartida
    └── Comprobaciones/               # Scripts de validación
        ├── EstadisticaInscripcion
        ├── VistaDetallesdePartida
        ├── VistaJugadoresConfirmados
        └── VistaPartidasporJugador
```

---

## 📊 Relaciones entre Tablas

### Diagrama de Relaciones

```
┌─────────────┐
│   Jugador   │
│   (PK: JID) │
└──────┬──────┘
       │
       ├─────────────────┬──────────────────┐
       │                 │                  │
       │ 1:N             │ 1:N              │ 1:N
       │                 │                  │
       ▼                 ▼                  ▼
┌─────────────────┐  ┌───────────────┐  ┌──────────────┐
│  Inscripcion    │  │ Participacion │  │   Partida    │
│                 │  │               │  │  (PK: ParID) │
└─────────────────┘  └────────┬──────┘  └──────────────┘
                               │
                               │ 1:N
                               ▼
                          ┌─────────────┐
                          │   Partida   │
                          └─────────────┘
```

### Reglas de Integridad

- Un **Jugador** puede tener múltiples **Inscripciones**
- Un **Jugador** puede participar en múltiples **Partidas**
- Una **Partida** puede tener múltiples **Participaciones**
- Cada **Participacion** registra el resultado del jugador en la partida

---

## 🔧 Componentes SQL

### Tablas (4)
- `Jugador`: Información de participantes
- `Partida`: Programación de partidas
- `Participacion`: Relación jugador-partida con resultados
- `Inscripcion`: Control de inscripciones y confirmaciones

### Vistas (4)
- `VistaDetallePartidas`: Detalles completos de cada partida
- `VistaEstadisticasInscripcion`: Estadísticas de inscripciones
- `VistaJugadoresConfirmados`: Listado de jugadores confirmados
- `VistaPartidasPorJugador`: Historial de partidas por jugador

### Funciones (5)
- `ContarParticipantesConfirmados()`: Cuenta participantes confirmados
- `EstaConfirmado()`: Verifica si un jugador está confirmado
- `TotalJugadoresEnPartida()`: Cuenta jugadores en una partida
- `TotalPartidasPorJugador()`: Cuenta partidas de un jugador
- `UltimaPartidaPorJugador()`: Obtiene última partida de un jugador

### Procedimientos (5)
- `AgregarJugadorAPartida`: Inscribe un jugador en una partida
- `ConfirmarParticipacion`: Confirma participación de un jugador
- `EliminarInscripcionesNoConfirmadas`: Limpia inscripciones sin confirmar
- `RegistrarPartida`: Crea una nueva partida
- `ReporteParticipacionPorJugador`: Genera reporte de participaciones

### Índices (5)
- `IX_Inscripcion_Confirmacion`: Optimiza búsquedas por confirmación
- `IX_Jugador_Email`: Búsqueda rápida por email
- `IX_Participacion_Jugador`: Consultas por jugador
- `IX_Participacion_Partida`: Consultas por partida
- `IX_Partida_FechaHora`: Búsquedas por fecha y hora

---

## 📸 Capturas de Pantalla

### Vistas SQL
Consulta la carpeta `Docs/Capturas/Vistas/` para ver ejemplos visuales de:
- Detalles de partidas
- Estadísticas de inscripción
- Jugadores confirmados
- Historial de partidas por jugador

### Procedimientos
Consulta `Docs/Capturas/Procedimientos/` para ver la ejecución de:
- Registros de nuevos jugadores
- Confirmación de participaciones
- Generación de reportes

### Datos y Validaciones
Consulta `Docs/Capturas/Comprobaciones/` para verificar:
- Integridad de datos
- Validación de restricciones
- Resultado de operaciones

---

## 🚀 Cómo Usar

### 1. Crear la Base de Datos
Ejecuta los scripts en este orden:
1. `SQL/Tablas/*` - Crear todas las tablas
2. `SQL/Indices/*` - Crear índices
3. `SQL/Funciones/*` - Crear funciones
4. `SQL/Procedimientos/*` - Crear procedimientos
5. `SQL/Vistas/*` - Crear vistas

### 2. Cargar Datos de Prueba
Ejecuta los scripts en `SQL/Datos de prueba/`:
1. `AgregarDatosaJugador`
2. `AgregarDatosaPartida`
3. `AgregarDatosaInscripcion`
4. `AgregarDatosaParticipacion`

### 3. Ejecutar Comprobaciones
Ejecuta los scripts en `SQL/Comprobaciones/` para validar:
- Integridad de datos
- Funcionamiento de vistas
- Resultados de queries

---

## 📈 Estadísticas del Proyecto

| Componente | Cantidad |
|-----------|----------|
| Tablas | 4 |
| Vistas | 4 |
| Funciones | 5 |
| Procedimientos | 5 |
| Índices | 5 |
| Scripts de Datos | 4 |
| Comprobaciones | 4 |
| **Total** | **31 componentes** |

---

## 👤 Autor

**Proyecto de Base de Datos**
- Caso No. 2 - Unidad 2
- Área: Gestión de Torneos Deportivos
- Tema: Sistema de Base de Datos para Torneo de Ajedrez

---

## 📝 Notas

- Todos los scripts están documentados con comentarios explicativos
- Se incluyen datos de prueba para validación
- Los índices mejoran significativamente el rendimiento en búsquedas
- Las vistas simplifican consultas complejas
- Los procedimientos encapsulan lógica de negocio

---

**Última actualización**: Noviembre 13, 2025

