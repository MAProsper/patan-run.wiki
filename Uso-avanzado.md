Mediante variables de entorno se puede modificar el comportamiento de la herramienta ante ciertas acciones.

**Importante**: Revisar la sección de [historial](Historial-de-ejecuciones) antes de realizar cualquier modificación.

# Cómo modificar variables de entorno
Los procedimientos mostrados a continuación se pueden repetir para modificar varios comportamientos simultáneamente.

## Modificación temporal
Ejecuta la herramienta precediéndola por la variable que quieras modificar.
```
VARIABLE=VALOR patan-run [args...]
```

## Modificación permanente
Modifica en el fichero de configuración del shell (en `bash` es `~/.bashrc`) la línea mostrada abajo; añade la variable que quieras modificar después del `=`.
```
alias patan-run=VARIABLE=VALOR\ ...
```

# Modificaciones disponibles
**Importante**: Los valores modificados deben poder usarse sin necesidad de codificación (`\n`, `\ `, ...) o expansión (`$USER`, `~`, ...).

## `ID`: Identificador de ejecución
Utilizado para identificar ejecuciones en el historial.
- Por defecto: fecha y hora en formato ISO 8601
- Ejemplo: `2021-01-23-20-30-40`

## `TMOUT`: Tiempo de inactividad
Período de gracia después de la desconexión; cuando se supera se piden las credenciales de nuevo.
- Unidades: segundos
- Por defecto: `256`
- Mínimo: `1`

## `PROXY`: Usuario del proxy
Usuario con el cual identificarse en el proxy antes de conectarse al servidor remoto.
- Por defecto: `$USER`
- Ejemplo: `al386125`

## `ENV`: Fichero de configuración del shell
Utilizado durante la instalación y la desinstalación.
- Relativo a: raíz del proyecto
- Por defecto: `~/.${SHELL}rc`
- Ejemplo: `~/.bashrc`

## `HIST`: Directorio del historial
Directorio donde se guardan todos los datos relativos a las ejecuciones.
- Relativo a: directorio personal remoto
- Por defecto: `~/.local/state/patan-run`

## `SRC`: Fichero de subcomandos adicionales
Utilizado para añadir subcomandos sin modificar la herramienta.
- Relativo a: raíz del proyecto
- Ejemplo: `./patan-run-subcommand`
