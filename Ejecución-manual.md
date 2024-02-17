Si el cliente **SSH** es reciente se debe modificar cada conexión, lo cual incluye:
- Habilitar firmas **RSA** para clave del servidor:  `-o HostKeyAlgorithms=+ssh-rsa`
- Habilitar firmas **RSA** para claves publicas: `-o PubkeyAcceptedAlgorithms=+ssh-rsa`

---

1. Si estas remoto:
	- Conectarse por **VPN**, configurando manualmente un túnel **L2TP** con **IPSec**.
	- Transferir el proyecto a `lynx.uji.es` y abrir una terminal mediante **SSH**, lo cual incluye:
		1. Comprimir proyecto: `tar -czf proyecto.tgz proyecto/`.
		2. Enviar proyecto: `scp proyecto.tgz alXXXXXX@lynx.uji.es:` (autenticación).
		3. Conectarse: `ssh alXXXXXX@lynx.uji.es` (autenticación).
2. Transferir el proyecto a `patan.act.uji.es` y abrir una terminal mediante **SSH**, lo cual incluye:
	1. Comprimir proyecto: `tar -czf proyecto.tgz proyecto/` (si no lo estaba).
	2. Enviar proyecto: `scp proyecto.tgz alXXXXXX@patan.act.uji.es:` (autenticación).
	3. Conectarse: `ssh alXXXXXX@patan.act.uji.es` (autenticación).
	4. Descomprimir proyecto: `tar -xzf proyecto.tgz`.
3. Crear un directorio para la practica con el proyecto y la plantilla relevante, lo cual incluye:
	1. Crear una carpeta: `mkdir PracticaXXX`.
	2. Mover el proyecto: `mv proyecto PracticaXXX/`.
	3. Copiar la plantilla: `cp Scripts/PlantillaXXX.pbs PracticaXXX/Practica.pbs`.
4. Modificar por terminal la plantilla a según el proyecto, lo cual incluye:
	- Modificar parámetros de **PBS** (si varían los recursos).
	- Definir compilación de proyecto: `$MPICC ./src.c ...`, ...
	- Definir ejecución de proyecto: `$MPIRUN -np $NNODES $MPITOPT ./exe ...`, ...
5. Lazar la tarea a la cola y apuntar el identificador: `qsub PracticaXXX/Practica.pbs`.
6. Monitorizar que la tarea se ejecute correctamente, lo cual incluye:
	- Revisar cola: `qstat`.
	- Eliminar si bloqueada: `qdel YYYY` (identificador de cola).
7. Revisar la salida consultando los ficheros `oYYYY` (salida estándar) y `eYYYY` (salida de error).
