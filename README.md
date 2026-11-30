# Monitorizacion

## 1. PS – Monitorización de procesos

**Finalidad:** permite visualizar los procesos
que se están ejecutando en Linux.

**Ejemplo:**

```bash
ps aux
# Práctica: Monitorización de sistemas Linux

## 1. Objetivo

El objetivo de esta práctica es conocer y utilizar las principales herramientas de monitorización disponibles en sistemas Linux, aprendiendo a interpretar la información que proporcionan sobre el funcionamiento y rendimiento de un servidor.

Se utilizarán diferentes comandos para controlar los procesos, la CPU, la memoria RAM, el almacenamiento, el tráfico de red y los puertos de conexión.

## 2. Instalación de herramientas

Para instalar las herramientas necesarias en Ubuntu, primero actualizamos los repositorios:

```bash
sudo apt update
```

Después instalamos las herramientas:

```bash
sudo apt install htop atop sysstat tcpdump tcptrack iptraf-ng bmon nmap -y
```

- `apt update`: actualiza la lista de paquetes disponibles.
- `apt install`: instala los programas.
- `-y`: acepta automáticamente la instalación.

---

# 3. Desarrollo de la práctica

## 3.1. Procesos y CPU

### 1. Comando ps

**Finalidad:**

El comando `ps` permite mostrar información sobre los procesos que se están ejecutando en el sistema. Permite consultar el identificador de cada proceso, el usuario que lo ejecuta y el consumo de recursos.

**Sintaxis:**

```bash
ps [opciones]
```

**Opciones principales:**

- `-a`: muestra procesos asociados a terminales.
- `-u`: muestra información detallada del usuario y del consumo de recursos.
- `-x`: incluye procesos que no están asociados a una terminal.

**Ejemplo:**

```bash
ps aux
```

Este comando muestra una lista detallada de los procesos activos.

**Interpretación:**

En el resultado aparecen datos como el usuario, el PID, el porcentaje de CPU (`%CPU`) y el porcentaje de memoria utilizado (`%MEM`). Esta información permite identificar procesos que consumen demasiados recursos.

### 2. Comando top

**Finalidad:**

El comando `top` permite monitorizar en tiempo real los procesos que se están ejecutando, mostrando el consumo de CPU y memoria RAM.

**Sintaxis:**

```bash
top [opciones]
```

**Opciones principales:**

- `-d`: establece el intervalo de actualización.
- `-u`: muestra los procesos de un usuario concreto.
- `-p`: muestra información de un PID específico.

**Ejemplo:**

```bash
top
```

También podemos actualizar la información cada dos segundos:

```bash
top -d 2
```

**Interpretación:**

Muestra información general del sistema, como el tiempo de actividad, la carga del sistema, la memoria utilizada y los procesos activos. Permite detectar procesos que consumen demasiada CPU o memoria.

### 3. Comando htop

**Finalidad:**

`htop` es una herramienta interactiva que permite visualizar y administrar procesos. Es una alternativa más visual que `top`, ya que utiliza barras de colores para representar el consumo de CPU y memoria.

**Sintaxis:**

```bash
htop [opciones]
```

**Opciones principales:**

- `-u`: filtra los procesos de un usuario.
- `-p`: muestra uno o varios procesos mediante su PID.
- `-d`: establece el intervalo de actualización.

**Ejemplo:**

```bash
htop
```

Para mostrar procesos de un usuario:

```bash
htop -u root
```

**Interpretación:**

La pantalla muestra el consumo de CPU, memoria RAM y procesos activos. Permite ordenar procesos, buscar uno concreto y finalizar procesos cuando sea necesario y se tengan permisos.

### 4. Comando atop

**Finalidad:**

`atop` permite monitorizar el rendimiento del sistema y observar el consumo de recursos por parte de los procesos. Muestra información sobre CPU, memoria, disco y red.

**Sintaxis:**

```bash
atop [intervalo]
```

**Opciones principales:**

- `-d`: muestra información relacionada con los discos.
- `-m`: muestra información de memoria.
- `-n`: muestra información de red.

**Ejemplo:**

```bash
sudo atop
```

También podemos actualizar los datos cada cinco segundos:

```bash
sudo atop 5
```

**Interpretación:**

Permite observar qué procesos consumen más recursos y comprobar el estado general del sistema. Es útil para investigar problemas de rendimiento.

---

## 3.2. Memoria RAM

### 5. Comando free

**Finalidad:**

El comando `free` permite consultar la cantidad de memoria RAM utilizada, libre y disponible, así como el uso de la memoria swap.

**Sintaxis:**

```bash
free [opciones]
```

**Opciones principales:**

- `-h`: muestra los tamaños en unidades fáciles de leer, como MB o GB.
- `-m`: muestra los valores en megabytes.
- `-g`: muestra los valores en gigabytes.
- `-s`: actualiza la información cada cierto número de segundos.

**Ejemplo:**

```bash
free -h
```

Para actualizar los datos cada dos segundos:

```bash
free -h -s 2
```

**Interpretación:**

Muestra la memoria total, utilizada, libre y disponible. El dato `available` indica aproximadamente cuánta memoria puede utilizarse sin recurrir a la swap. Sirve para detectar si el servidor tiene poca memoria disponible.

---

## 3.3. Almacenamiento

### 6. Comando df

**Finalidad:**

El comando `df` permite consultar el espacio disponible y utilizado en los sistemas de archivos y particiones del disco.

**Sintaxis:**

```bash
df [opciones] [ruta]
```

**Opciones principales:**

- `-h`: muestra los tamaños en unidades legibles.
- `-T`: muestra el tipo de sistema de archivos.
- `-i`: muestra el uso de los inodos.

**Ejemplo:**

```bash
df -h
```

Para mostrar también el tipo de sistema de archivos:

```bash
df -hT
```

**Interpretación:**

Muestra el tamaño total, el espacio utilizado, el espacio disponible y el porcentaje de uso de cada sistema de archivos. Permite detectar particiones que están cerca de quedarse sin espacio.

### 7. Comando du

**Finalidad:**

El comando `du` permite conocer cuánto espacio ocupa un directorio o archivo en el disco.

**Sintaxis:**

```bash
du [opciones] [ruta]
```

**Opciones principales:**

- `-h`: muestra los tamaños en unidades legibles.
- `-s`: muestra únicamente el total del directorio.
- `-a`: muestra también los archivos individuales.

**Ejemplo:**

```bash
du -sh /home
```

Para consultar el espacio ocupado por los directorios dentro de `/home`:

```bash
du -h --max-depth=1 /home
```

**Interpretación:**

Muestra el espacio que ocupan los directorios y archivos. Es útil para localizar qué carpetas están consumiendo más almacenamiento y decidir qué archivos se pueden revisar o eliminar.

### 8. Comando iostat

**Finalidad:**

El comando `iostat` permite monitorizar las estadísticas de entrada y salida del disco. Ayuda a detectar problemas de rendimiento y posibles cuellos de botella en el almacenamiento.

**Sintaxis:**

```bash
iostat [opciones] [intervalo] [repeticiones]
```

**Opciones principales:**

- `-x`: muestra estadísticas ampliadas de los dispositivos.
- `-d`: muestra estadísticas de los dispositivos de almacenamiento.
- `-c`: muestra estadísticas de CPU.

**Ejemplo:**

```bash
iostat -x 2 3
```

Este comando muestra estadísticas ampliadas cada dos segundos y realiza tres actualizaciones.

**Interpretación:**

Muestra información sobre las operaciones de lectura y escritura, la velocidad de transferencia y la utilización de los discos. Un porcentaje elevado de utilización puede indicar que el dispositivo está trabajando intensamente.

---

## 3.4. Tráfico de red

### 9. Comando tcpdump

**Finalidad:**

`tcpdump` permite capturar y analizar paquetes que circulan por una interfaz de red. Es útil para diagnosticar problemas de comunicación y analizar el tráfico.

**Sintaxis:**

```bash
sudo tcpdump [opciones] [filtro]
```

**Opciones principales:**

- `-i`: selecciona la interfaz de red.
- `-c`: limita el número de paquetes capturados.
- `-n`: evita resolver nombres de direcciones IP y
