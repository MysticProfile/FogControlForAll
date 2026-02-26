# FogControlForAll

Plugin para **SCP: Secret Laboratory** (EXILED) que aplica efecto de niebla (FogControl) a jugadores bajo ciertas condiciones.

## Funcionalidad

- Aplica efecto FogControl a jugadores específicos.
- Configurable según rol o contexto (ej. zombies).
- Intensidad de niebla ajustable.
- Útil para crear ambientes especiales o limitar visibilidad.

## Configuración

| Opción | Descripción | Default |
|--------|-------------|---------|
| `IsEnabled` | Activa/desactiva el plugin | `true` |
| `Debug` | Muestra logs de depuración | `false` |
| `FogIntensity` | Intensidad del efecto de niebla | `0` |

## Compilación

```bash
dotnet build .\FogControlForAll\FogControlForAll.csproj -c EXILED
```

## Instalación

Copiar `FogControlForAll-EXILED.dll` a `EXILED/Plugins/` y reiniciar el servidor.
