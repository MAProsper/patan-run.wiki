# Funciones adicionales
Ademas de ejecutar proyectos la herramienta pose multitud de funciones adiciones.

## Uso sin instalación
Permite ejecutar cualquier subcomando sin necesitar instalar la herramienta.
```
bash ./patan-run alXXXXXX [args...]
```
Cada subcomando debe precederse con el usuario a utilizar; el permiso de ejecución es opcional, si aplicado, `bash` es opcional.

## Terminal remoto
Tansfiere el proyecto y abre un terminal en el sevidor remoto, util para depuración.
```
patan-run ssh [args...]
```

## Ayuda de comando y subcomado
Muestra ayuda tanto del comando principal como de subcomandos.
```
patan-run [java|...]
```

## Información de la herramienta actual
Muestra la fuente, descripción, autores y version de la heramienta.
```
patan-run version
```

## Desinstalación
Elimina el programa y cualquier modificacion que haya causado.
```
patan-run remove
```

# Modificaciones de comportamiento
Mediante variables de entorno uno puede modificar el comportamiento de la herramienta ante ciertas acciones.

**Importante**: Revisar la sección de [historial](Historial-de-ejecuciones) antes de realizar cualquier modificación.

## Metodo de aplicación
Los procedimientos mostrados a continuacion se pueden repetir para modificar varios comportameintos simultaneamente.

### Modificación temporal
Ejecuta la herramienta precediendola por la variable que quieras modificar.
```
VARIABLE=VALOR patan-run [args...]
```

### Modificación permanente
Modifica en el fichero de configuración del shell la linea mostrada (en `bash` es `~/.bashrc`), añade la variable a modificar despues del `=`.
```
alias 'patan-run=VARIABLE=VALOR ...'
```

## Modificaciones disponibles
**Importante**: Los valores modificados deben poder usarse sin necesidad de condificación o expansión.

### `ID`: Identificador de ejecución
Utilizado para identificar ejecuciones en el historial.
- Por defecto: fecha y hora en formato ISO 8601
- Ejemplo: `2021-01-23-20-30-40`

### `TMOUT`: Tiempo de inactividad
Período de gracia despues de la desconexión, cuando se supera se piden las credenciales de nuevo.
- Unidades: segundos
- Por defecto: `256`
- Minimo: `1`

### `PROXY`: Usuario del proxy
Usuario con el caul identificarse en el proxy antes de conectar con el servidor remoto.
- Por defecto: `$USER`
- Ejemplo: `al386125`

### `ENV`: Fichero de configuración del shell
Utilizado durante la instalación y desinstalación.
- Relativo a: raiz del proyecto
- Por defecto: `~/.${SHELL}rc`
- Ejemplo: `~/.bashrc`

### `HIST`: Directorio del historial
Directorio donde se guardan todos los datos realativos a las ejecuciones.
- Relativo a: directorio personal remoto
- Por defecto: `~/.local/state/patan-run`