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

## Ayuda con el subcomado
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

### Modificación unica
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

### `ID`
Indentificador de ejecucion, utilizado en el historial.
- Por defecto: fecha y hora en formato ISO 8601
- Ejemplo: `2021-01-23-20-30-40`

### `TMOUT`
Tiempo de inactividad en segundos, cuando se supera se pediran de nuevo las credenciales.
- Por defecto: `256`
- Minimo: `1`

### `PROXY`
Nombre de cuenta para usar en el proxy.
- Por defecto: `$USER`
- Ejemplo: `al386125`

### `ENV`
Ruta al fichero de configuracion del shell, relativa a la raiz del proyecto, utilizado durante la instalación.
- Por defecto: `~/.${SHELL}rc`
- Ejemplo: `~/.bashrc`

### `HIST`
Ruta al directorio del historial, relativa al directorio personal remoto.
- Por defecto: `~/.local/state/patan-run`