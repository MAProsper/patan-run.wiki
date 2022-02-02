# Subcomandos adicionales
Ademas de ejecutar proyectos la herramienta pose multitud de subcomandos adiciones.

## Desinstalación
```
patan-run remove
```

## Terminal remota
```
patan-run ssh [args...]
```

## Ayuda con el subcomado
```
patan-run [java|...]
```

## Información de la herramienta actual
```
patan-run version
```

## Uso sin instalación
```
bash ./patan-run alXXXXXX [args...]
```
Permiso de ejecucion opcional, si aplicado, `bash` es opcional.

# Modificaciones de comportamiento
Mediante variables de entorno uno puede modificar temporalmente el comportamiento de la herramienta ante ciertos subcomandos.

**Importante**: Todos los valores deben poder usarse sin necesitar codificación o expansión alguna.

## `ID`
Indentificador de ejecucion, utilizado en el historial.
- Por defecto: fecha y hora en formato ISO 8601
- Ejemplo: `2021-01-23-20-30-40`

## `TMOUT`
Tiempo de inactividad en segundos, cuando se supera se pediran de nuevo las credenciales.
- Por defecto: `256`
- Minimo: `1`

## `PROXY`
Nombre de cuenta para usar en el proxy.
- Por defecto: `$USER`
- Ejemplo: `al386125`

## `ENV`
Ruta al fichero de configuracion del shell, relativa a la raiz del proyecto.
- Por defecto: `~/.${SHELL}rc`
- Ejemplo: `~/.bashrc`

## `HIST`
Ruta al directorio del historial, relativa al directorio personal remoto.
- Por defecto: `~/.local/state/patan-run`