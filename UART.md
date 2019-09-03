La placa tiene dos cabeceras para conexión ya soldadas, una más próxima a la parte posterior (conexiones) que la otra.
Esta cabecera más posterior es la conexión serie al chip principal Broadcom, la otra cabecera es del chip 5G de Quantenna (que por el momento no tocaré ya que en mi placa el chip está muerto).

Necesitaremos un conversor serie que acepte niveles lógicos de 3.3V, solo conectaremos TX, RX y GND como se indica en la imagen.

La conexión GND se puede hacer en otro lugar de la placa a 0V si resulta más cómodo, como por ejemplo la caja metálica del módulo GPON

La configuración del puerto será la habitual (8-N-1) con una velocidad de 115200 baudios, en mi caso uso GtkTerm pero cualquier monitor serie debería servir (picocom, etc..)

![Pinout](https://raw.githubusercontent.com/daniel-dona/askey_RTF3505VW_hacking/master/info/uart_pinout.jpeg)