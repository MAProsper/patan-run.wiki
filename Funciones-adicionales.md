Además de ejecutar proyectos, la herramienta posee multitud de funciones adicionales.

# Uso sin instalación
Permite ejecutar cualquier subcomando sin tener que instalar la herramienta.
```
bash ./patan-run alXXXXXX [args...]
```
Cada subcomando debe precederse con el usuario a utilizar. El permiso de ejecución es opcional, pero si aplicado, no hace falta incluir la palabra `bash`.

# Terminal remoto
Transfiere el proyecto y abre un terminal en el servidor remoto (útil para depuración).
```
patan-run ssh [args...]
```

# Ayuda de comando y subcomando
Muestra ayuda tanto del comando principal como de subcomandos.
```
patan-run [java|...]
```

# Actualización
Actualiza la herramienta.
```
patan-run update
```
**MacOS** y **Android** requieren la instalación de `wget` (generalmente preinstalado en otros sistemas).

# Desinstalación
Elimina la herramienta y cualquier modificación que haya causado.
```
patan-run remove
```

# Información de la herramienta actual
Muestra la fuente, descripción, autor y versión de la herramienta.
```
patan-run version
```