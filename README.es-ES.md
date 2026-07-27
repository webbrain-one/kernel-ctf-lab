# kernel-ctf-lab

> 5 módulos de kernel vulnerables. Mitigaciones progresivas. Bugs realistas. Consigue root.

## Reglas

- Cada desafío tiene un **módulo de kernel vulnerable** que se ejecuta dentro de una VM de QEMU.
- Comienzas como **uid 1000**. La bandera (flag) está en `/root/flag.txt` (root:400).
- El código fuente completo está en `src/`. Léelo, haz ingeniería inversa al `.ko`, o ambos; tú decides.
- Usa las herramientas que quieras: Ghidra, IDA, GDB, pwntools, ropper; cualquier cosa es válida.
- Cada desafío tiene un **nivel recomendado** donde se aplica la técnica prevista. También puedes ejecutar cualquier desafío en cualquier nivel para practicar más.
- Cada desafío se basa en el anterior. El ROP (CH02) se reutiliza en CH03 (stack pivot), luego el enfoque "data-only" (CH04) te muestra que no siempre es necesario. CH05 une todo.

## Inicio Rápido

```bash
git clone https://github.com/0xCD4/kernel-ctf-lab.git
cd kernel-ctf-lab

# descargar binarios pre-construidos desde Releases
# https://github.com/0xCD4/kernel-ctf-lab/releases

sudo apt install -y qemu-system-x86 gdb gcc busybox-static

cd challenges/ch01-echo-chamber
./run.sh 0
```

## Kernel

Necesitas un `bzImage` en la raíz del repositorio. Obtenlo de los releases o construye uno:

```bash
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.1.75.tar.xz
tar xf linux-6.1.75.tar.xz && cd linux-6.1.75
make defconfig
scripts/config -e CONFIG_DEBUG_INFO -e CONFIG_GDB_SCRIPTS \
               -e CONFIG_KALLSYMS -e CONFIG_KALLSYMS_ALL
make -j$(nproc)
cp arch/x86/boot/bzImage ../
```

O ejecuta `./build.sh` para construir todo desde cero.

## Progresión de Desafíos

Los desafíos están diseñados como un currículo coherente. Cada uno introduce exactamente un nuevo concepto de explotación mientras se construye sobre todo lo aprendido anteriormente.

```
CH01  →  CH02  →  CH03  →  CH04  →  CH05
 │        │        │        │        │
 │        │        │        │        └─ + race conditions, + KPTI bypass
 │        │        │        └─ + integer bugs, + data-only attacks, + canaries
 │        │        └─ + heap exploitation, + SMAP bypass (stack pivot)
 │        └─ + kernel ROP, + KASLR bypass, + SMEP
 └─ fundamentos de ret2usr
```

### ¿Por qué se introduce el ROP del kernel temprano?

Este laboratorio tiene dos estilos de exploit:

- CH01-CH03: ataques de flujo de control (desbordamiento de pila, ROP de kernel, stack pivot con SMAP).
- CH04-CH05: ataques solo de datos (bugs de enteros/race, corrupción de heap, ganancia de privilegios sin ROP).

CH02 está temprano a propósito. Aprendes cómo regresar al modo de usuario una vez, y luego lo reutilizas más adelante.

## Rutas de Aprendizaje (opcionales)

Si quieres un camino simple, usa una de estas rutas:

### Ruta A - Flujo de Control

1. **CH01**: conceptos básicos de ret2usr
2. **CH02**: ROP de kernel y fuga de KASLR
3. **CH03**: UAF de heap, stack pivot, límites de SMAP

### Ruta B - Solo Datos

1. **CH04**: desbordamiento de enteros hacia OOB de heap y `modprobe_path`
2. **CH05**: race de refcount, double free, sobrescritura directa de `cred`

El orden predeterminado sigue funcionando. Estas rutas son opcionales.

## Desafíos

### ch01-echo-chamber -- fundamentos de ret2usr

- **Dispositivo:** `/dev/echo`
- **Interfaz:** `read()` / `write()`
- **Fuente:** `src/ch01-echo-chamber/vuln_echo.c`
- **Nivel:** 0 (sin mitigaciones)
- **Nuevo concepto:** Explotación básica del kernel - diseño de la pila (stack layout), `commit_creds(prepare_kernel_cred(0))`, ret2usr

<details>
<summary>Pista</summary>

El controlador almacena tu mensaje en la pila. ¿Qué pasa cuando tu mensaje es más grande que el búfer? Mira qué hay entre las variables locales y la dirección de retorno. `/proc/kallsyms` te dice dónde reside todo.
</details>

---

### ch02-echo-chamber-v2 -- kernel ROP

- **Dispositivo:** `/dev/echo2`
- **Interfaz:** `read()` / `write()`
- **Fuente:** `src/ch02-echo-chamber-v2/vuln_echo2.c`
- **Nivel:** 2 (SMEP + KASLR)
- **Nuevo concepto:** Bypass de SMEP mediante cadena ROP, bypass de KASLR mediante fuga de información (info leak), búsqueda de gadgets

<details>
<summary>Pista</summary>

Mismo desbordamiento que en CH01, pero ret2usr ya no funciona: SMEP evita que la CPU ejecute código de espacio de usuario en el anillo 0. El manejador de lectura te entrega más bytes de los que contiene el búfer. ¿Qué hay en esos bytes extra? Una vez que conozcas la base del kernel, construye una cadena: `prepare_kernel_cred` → `commit_creds` → `swapgs_restore_regs_and_return_to_usermode`.
</details>

---

### ch03-object-store -- explotación de heap (UAF)

- **Dispositivo:** `/dev/objstore`
- **Interfaz:** `ioctl()` -- 4 comandos (create / read / write / delete)
- **Fuente:** `src/ch03-object-store/vuln_objstore.c`
- **Nivel:** 3 (SMEP + KASLR + SMAP)
- **Nuevo concepto:** Use-after-free, heap spray con `tty_struct`, stack pivot, bypass de SMAP
- **Nota de diseño:** Esta interfaz usa una copia de ioctl para los metadatos y otra para los datos de la carga útil. Muchos controladores reales hacen esto.

<details>
<summary>Pista</summary>

Crea un objeto, elimínalo y luego lee a través del puntero obsoleto. Los objetos son de 1024 bytes, el mismo slab que `tty_struct`. Abre `/dev/ptmx` repetidamente para hacer spray de estructuras tty en el espacio liberado. El puntero `tty_operations` filtra la base del kernel. Sobrescríbelo para redirigir una operación de tty a un gadget de stack-pivot. SMAP bloquea el acceso directo a la memoria del espacio de usuario; tu cadena ROP debe residir en la memoria del kernel.
</details>

---

### ch04-secure-alloc -- explotación solo de datos

- **Dispositivo:** `/dev/secalloc`
- **Interfaz:** `ioctl()` -- 4 comandos (create / write / read / destroy)
- **Fuente:** `src/ch04-secure-alloc/vuln_secalloc.c`
- **Nivel:** 4 (SMEP + KASLR + SMAP + canarios de pila)
- **Nuevo concepto:** Desbordamiento de enteros en aritmética de tamaño, OOB de heap vía `msg_msg`, sobrescritura de `modprobe_path` - **no se requiere ROP**

<details>
<summary>Pista</summary>

El controlador añade un encabezado de 64 bytes al tamaño solicitado usando aritmética de 32 bits. ¿Qué pasa cuando la suma sobrepasa `0xFFFFFFFF`? Una asignación diminuta con un tamaño de datos registrado enorme. Usa `msgsnd`/`msgrcv` para preparar el heap con estructuras `msg_msg`. Corrompe un `msg_msg` adyacente para construir una lectura arbitraria. Busca y sobrescribe `modprobe_path`, luego dispáralo con un formato de binario desconocido. Los canarios de pila hacen que el ROP sea costoso; este desafío premia un enfoque solo de datos.
</details>

---

### ch05-concurrent-log -- race conditions

- **Dispositivo:** `/dev/conclog`
- **Interfaz:** `ioctl()` -- 4 comandos (alloc / read / write / put)
- **Fuente:** `src/ch05-concurrent-log/vuln_conclog.c`
- **Nota:** Requiere multi-núcleo. Todos los niveles se ejecutan con `-smp 2`.
- **Nivel:** 4 (todas las mitigaciones)
- **Nuevo concepto:** Refcount no atómico → double free, `userfaultfd`/FUSE para estabilización de race, spray de `pipe_buffer`, sobrescritura directa de cred

<details>
<summary>Pista</summary>

El contador de referencias es un `int` simple, no un `atomic_t`. La ruta de decremento usa un bloqueo compartido (read lock); dos CPUs pueden entrar simultáneamente. Haz race de dos hilos en el comando put: ambos leen refcount=1, ambos decrementan, ambos liberan. Usa `userfaultfd` para ampliar la ventana. Después del double free, haz spray con estructuras `pipe_buffer` (también kmalloc-256 -- usa `pipe()` + `write()`). El puntero `pipe_buffer->ops` filtra la base del kernel. Corrompe `pipe_buffer->page` para lectura/escritura arbitraria, luego recorre la lista de tareas para encontrar tu estructura cred y poner a cero uid/gid. Esto es diferente a CH04: allí apuntaste a `modprobe_path` (un global); aquí apuntas a la estructura `cred` de tu proceso (en el heap).
</details>

## Niveles de Mitigación

Cada desafío soporta 5 niveles de dificultad a través de `./run.sh <level>`. Los desafíos vienen por defecto en su nivel previsto, pero puedes sobrescribirlo.

| Nivel | SMEP | SMAP | KASLR | KPTI | Lo que necesitas |
|-------|------|------|-------|------|---------------|
| 0 | off | off | off | off | ret2usr funciona directamente. |
| 1 | on | off | off | off | No se puede ejecutar código de espacio de usuario desde el anillo 0. Necesitas ROP. |
| 2 | on | off | on | off | La base del kernel está aleatorizada. Necesitas una fuga de información. |
| 3 | on | on | on | off | No se puede acceder a la memoria del espacio de usuario desde el anillo 0. Necesitas stack pivot. |
| 4 | on | on | on | on | Tablas de páginas separadas. Necesitas un retorno limpio al espacio de usuario. |

## GDB

Cada desafío expone un stub de GDB en el puerto 1234.

```bash
gdb ./linux-6.1.75/vmlinux
(gdb) target remote :1234
(gdb) c
```

Encuentra la dirección base del módulo dentro de la VM:
```
cat /proc/modules | grep vuln
```

## Ingeniería Inversa de los Archivos .ko

Los módulos del kernel son objetos ELF. Cárgalos en Ghidra o IDA. Busca:

- `init_module` -- registra el dispositivo
- estructura `file_operations` -- punteros a funciones para read/write/ioctl
- `copy_from_user` / `copy_to_user` -- datos que cruzan el límite del kernel
- `kmalloc` / `kfree` -- asignaciones de heap
- constantes de comandos ioctl
- diseños de estructuras (struct layouts)

```bash
file challenges/ch01-echo-chamber/vuln_echo.ko
readelf -s challenges/ch01-echo-chamber/vuln_echo.ko
```

## Regreso al Espacio de Usuario

Después de que `commit_creds(prepare_kernel_cred(0))` tenga éxito, necesitas regresar al espacio de usuario limpiamente. Cómo hacerlo depende de las mitigaciones activas.

**Sin KPTI (niveles 0-3):**

```
swapgs
iretq    ← push: SS, RSP, RFLAGS, CS, RIP (en ese orden) antes de la cadena
```

Guarda tus registros de modo usuario (`cs`, `ss`, `rsp`, `rflags`, `rip`) **antes** de entrar al kernel. Tu cadena ROP termina con `swapgs; iretq`, que saca estos cinco valores de la pila y te deposita de vuelta en tu función de espacio de usuario (normalmente una que llama a `system("/bin/sh")`).

**Con KPTI (nivel 4):**

KPTI separa las tablas de páginas del kernel y del usuario. Un simple `swapgs; iretq` fallará porque las páginas del kernel desaparecen al regresar. El kernel proporciona un trampolín:

```
swapgs_restore_regs_and_return_to_usermode
```

Búscalo con `grep swapgs_restore_regs /proc/kallsyms`. Tu cadena ROP debe saltar a esta función (salta las primeras instrucciones que hacen push de los registros; cae en el punto `mov rdi, rsp`). Esta función maneja el cambio de tabla de páginas y el `iretq` por ti.

Encuentra el offset exacto con GDB:
```
(gdb) disas swapgs_restore_regs_and_return_to_usermode
```

## Carga de Exploits

**Opción 1: Carpeta compartida (recomendado)** -- no requiere reconstruir:

```bash
gcc -static -o exploit exploit.c -lpthread
cp exploit challenges/ch01-echo-chamber/shared/
cd challenges/ch01-echo-chamber && ./run.sh 0
# dentro de la VM: /shared/exploit
```

Todos los scripts `run.sh` ya habilitan virtio-9p y montan `/shared` en el init. Así puedes probar nuevos exploits sin reconstruir el initramfs cada vez.

**Opción 2: Inyectar en initramfs:**

```bash
gcc -static -o exploit exploit.c -lpthread
./tools/inject_exploit.sh challenges/ch01-echo-chamber ./exploit
cd challenges/ch01-echo-chamber && ./run.sh 0
# dentro de la VM: /home/ctf/exploit
```

## Construcción Desde el Código Fuente

```bash
sudo apt install -y gcc make flex bison bc libelf-dev libssl-dev \
                    busybox-static cpio wget qemu-system-x86

./build.sh            # construcción completa: kernel + módulos + initramfs
./build.sh modules    # solo módulos (requiere árbol del kernel)
./build.sh initramfs  # solo initramfs (requiere archivos .ko compilados)
```

## Notas sobre realismo y variedad

- CH04 y CH05 pueden parecer similares porque ambos pueden terminar en una escalada de privilegios solo de datos. Pero utilizan diferentes tipos de bugs y diferentes objetivos (`msg_msg` + objetivo global vs race + `pipe_buffer` + objetivo `cred` en heap).
- Actualizaciones futuras pueden añadir ideas de heap grooming más difíciles, como patrones de refcount más fuertes y punteros colgantes menos directos.

## Si tu PR no muestra el README más reciente

Usa esta comprobación rápida:

```bash
git fetch origin
git checkout <tu-rama>
git rebase origin/<rama-objetivo>
git status
```

Si GitHub sigue mostrando un conflicto, resuelve `README.md` localmente, haz commit y sube los cambios otra vez.

## Verificación de Banderas (Flags)

```bash
./tools/verify_flag.sh ch01 "FLAG{tu_flag_aquí}"
```

Las banderas se verifican contra hashes SHA-256. No hay respuestas en texto plano en el repositorio.

---

0xcd4
