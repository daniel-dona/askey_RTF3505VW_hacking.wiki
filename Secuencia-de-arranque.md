Nuestro dispositivo emplea en cierto grado la secuencia habitual de arranque de un sistema Linux:

* **Cargador de arranque** en una región determinada de memoria (**CFE** es el cargador de arranque)

* El cargador de arranque busca una opción de arranque (**NAND o TFTP**) y un ejecutable que cargar (**vmlinux**); en teoría el mismo ejecutable debería poder cargarse mediante TFTP pero no he conseguido cargar el mismo fichero de la NAND mediante TFTP. Esto debería investigarse más ya que facilita realizar pruebas.

* Cargado el núcleo de Linux comienza la secuencia de inicializaciones de hardware y de servicios del Kernel

* Una vez finalizado lo anterior y teniendo montado el rootfs se invoca a **init**, que en este caso es gestionado por el binario **busybox**

* Busybox busca entradas en el fichero **/etc/inittab**, encontrando la siguiente:

> #::sysinit:/bin/sh -l -c "bcm_boot_launcher start"

Por lo que ejecuta el comando **bcm_boot_launcher** con el parámetro **start**

* Este ejecutable lo único que hace es ejecutar los scripts contenidos en /etc/rc3.d/ que empiecen por S, aquí la lista:

> lrwxrwxrwx    1 0        0               21 Mar 16  2018 /etc/rc3.d/S25mount-fs -> ../init.d/mount-fs.sh

> lrwxrwxrwx    1 0        0               24 Mar 16  2018 /etc/rc3.d/S26Mountauxfs -> ../init.d/mount-auxfs.sh

> lrwxrwxrwx    1 0        0               26 Mar 16  2018 /etc/rc3.d/S35system-config -> ../init.d/system-config.sh

> lrwxrwxrwx    1 0        0               29 Mar 16  2018 /etc/rc3.d/S45bcm-base-drivers -> ../init.d/bcm-base-drivers.sh

> lrwxrwxrwx    1 0        0               31 Mar 16  2018 /etc/rc3.d/S45gre-tunnel-drivers -> ../init.d/gre-tunnel-drivers.sh

> lrwxrwxrwx    1 0        0               34 Mar 16  2018 /etc/rc3.d/S46MountauxfsPostCheck -> ../init.d/mount-auxfs-postcheck.sh

> lrwxrwxrwx    1 0        0               25 Mar 16  2018 /etc/rc3.d/S50DropbearRsaKEY -> ../init.d/rsa_host_key.sh

> lrwxrwxrwx    1 0        0               23 Mar 16  2018 /etc/rc3.d/S63save-dmesg -> ../init.d/save-dmesg.sh

> lrwxrwxrwx    1 0        0               16 Mar 16  2018 /etc/rc3.d/S65smd -> ../init.d/smd.sh

* Cada uno de estos scripts realiza diferentes tareas, como el montaje de algunas partes del sistema de ficheros (excepto rootfs que ya lo estaba) o cargar drivers mediante técnicas avanzadas como insmod (?!). Cada uno de ellos merece un estudio pormenorizado. El script S65smd ejecuta un comando que carga toda la basura propia del fabricante/ISP así que evitando este podemos cargar un sistema funcional pero no los servicios basura habituales. Aquí empieza lo interesante...