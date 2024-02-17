Además de ejecutar proyectos, la herramienta posee multitud de funciones adicionales.

# Uso sin instalación
Permite ejecutar cualquier subcomando sin tener que instalar la herramienta.
```sh
bash ./patan-run alXXXXXX [java|...] [args...]
```
El permiso de ejecución es opcional, pero si aplicado, no hace falta incluir la palabra `bash`.

# Ayuda de comando y subcomando
Muestra ayuda tanto del comando principal como de subcomandos.
```sh
patan-run [java|...]
```

# Desinstalación
Elimina la herramienta y cualquier modificación que haya causado.
```sh
patan-run remove
```

# Información de la herramienta actual
Muestra la descripción, fuente, autor, colaboradores, licencia y versión de la herramienta.
```sh
patan-run version
```

# Reporte de ejecución
Genera un reporte del entorno y ejecución de subcomandos.
```sh
patan-run report [java|...] [args...]
```

