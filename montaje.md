## 1. Orden de trabajo - Equipo A

El ordenador de practicas puede estar averiado. No se exige que arranque.

**Fecha:** ____________________  **Puesto:** ____________________  **Equipo / etiqueta:** ____________________

**Integrante 1 - Nombre y apellidos:** Maisara Itzayana Aldana Aguilar

**Integrante 2 - Nombre y apellidos:** Morena Macias Pecvecc

**Integrante 3 - Nombre y apellidos (si procede):** ____________________

## 2. Recepcion e inspeccion visual - Equipo A

**Trabajo previsto:** [x] Revision / diagnostico  [x] Desmontaje y montaje

**Estado al recibirlo:** [ ] Completo  [ ] Faltan piezas  [x] Sucio  [ ] Danos visibles  [ ] Otro: ___________

**Sintomas conocidos, piezas ausentes o danos observados:**

No se conocen sintomas de funcionamiento, puesto que el equipo se recibio ya desconectado. Se observaron los siguientes danos: carcasa abollada, panel frontal y acumulacion de polvo.

## 3. Seguridad y preparacion - Equipo A

- [x] Desconectado de la corriente y perifericos
- [x] Boton de encendido pulsado tras desconectar
- [x] Superficie despejada y piezas organizadas
- [x] Fotografiado el estado inicial y las conexiones

**Herramientas utilizadas:** Papel, destornillador, recipiente para los tornillos, brocha, alcohol

No abrir la fuente. No forzar piezas. Ante danos o baterias, avisar al profesor.

## 4. Componentes identificados - Equipo A

Anotad lo que podais verificar. Si no se distingue, escribid "no identificado".

| Componente | Marca / modelo | Dato observado |
|---|---|---|
| Placa base | Gigabyte GA-B85M-DS3H | |
| Procesador | Intel Celeron G1840 | |
| RAM | Crucial modulos DDR3 | |
| Almacenamiento | HDD Seagate Barracuda 7200.10 | |
| Fuente | PowerMan (In Win) IP-S300EF7-2H | |
| Disipador / ventilador | Intel (Foxconn) | |
| Tarjetas / otros | Tarjeta WLAN PCI-E | |

## 5. Conexiones y observaciones - Equipo A

Identificad y marcad las conexiones presentes y comprobadas:

- [x] Alimentacion de la placa
- [x] Alimentacion de la CPU
- [x] Ventilador de la CPU
- [x] Datos de almacenamiento
- [x] Alimentacion del disco
- [x] Panel frontal

**Hay algun cable suelto, conector danado o conexion que no sepais identificar?**

Ninguno

**Fotografias de referencia (nombre de archivo o ubicacion):**

________________________________________________________________________


## 6. Registro del trabajo - Equipo A

Registrad unicamente lo que hayais hecho; marcad **N/P** si no procede.

| Operacion | Hecho | N/P | Foto / observaciones |
|---|:---:|:---:|---|
| Apertura y fotos iniciales | [x] | [ ] | |
| Desconexion y organizacion de cables | [x] | [ ] | |
| Desmontaje / montaje de memoria | [x] | [ ] | |
| Revision / montaje de almacenamiento | [x] | [ ] | |
| CPU y disipador, si se autoriza | [x] | [ ] | |
| Tarjetas de expansion | [x] | [ ] | |
| Reconexion y orden de cables | [x] | [ ] | |
| Cierre y limpieza del puesto | [x] | [ ] | |

## 7. Incidencia o reparacion - Equipo A

**Problema encontrado / hipotesis** (si no hay, indicadlo):

Ninguno

**Accion realizada y resultado observado:**

________________________________________________________________________

________________________________________________________________________

________________________________________________________________________

## 8. Comprobacion final - Equipo A

- [x] Piezas sujetas.
- [x] RAM encajada.
- [x] Cables revisados.
- [x] Sin tornillos sueltos.
- [x] Ventilador de CPU conectado.
- [x] Puesto recogido.

**Encendido autorizado?** [ ] Si  [ ] No

**Resultado / motivo:** ___________________________________________________

________________________________________________________________________


---

## 9. Identificacion y arranque - Equipo B

Utilizad vuestro propio ordenador funcional para los siguientes apartados.

**Equipo:** [x] Portatil  [ ] Sobremesa  [ ] Otro: ___________________________

**Linux:** [ ] Instalado directamente  [x] Maquina virtual

**Sistema operativo y version:** Ubuntu 26.04.1 LTS

**Si es virtual: sistema anfitrion y programa de virtualizacion:** Windows

**Arranca con normalidad? Que observais desde el encendido hasta el inicio?**

________________________________________________________________________

________________________________________________________________________

**Que es el POST y en que se diferencia de la UEFI y del sistema operativo?**

El POST es la autocomprobacion que hace el equipo al encenderse para verificar que el hardware basico responde. La UEFI es el firmware que inicializa el hardware y busca el sistema que arrancar. El sistema operativo se carga despues y es el que usa la persona.

**Habeis accedido a la UEFI o consultado informacion de ella? Que dato habeis visto?**

________________________________________________________________________

________________________________________________________________________

No cambieis ajustes de UEFI sin indicacion del profesor. Si no podeis acceder, indicadlo.

## 10. Linux: procesador - `lscpu`

Ejecutad `lscpu`. Adjuntad la salida revisada o indicad si el comando falla.

**Modelo / CPU presentada a Linux:** 13th Gen Intel(R) Core(TM) i9-13900H

**Arquitectura:** x86-64  **CPU logicas visibles:** 20

**Que diferencia hay entre nucleo e hilo? Que podeis concluir de la salida?**

El nucleo es una unidad fisica de procesamiento y el hilo es un flujo de ejecucion al que un nucleo puede acceder. Mi salida muestra 10 nucleos por socket y 2 hilos por nucleo: 10 x 2 = 20 CPU logicas.

## 11. Linux: memoria - `free -h`

Adjuntad las salidas de los comandos. Si alguno falla o no esta disponible, anotadlo. Antes de entregarlas, ocultad usuarios, nombres de equipo, numeros de serie y UUID. En una maquina virtual pueden mostrarse recursos virtuales, no el hardware fisico completo.

**Memoria total:** 15Gi  **Memoria disponible:** 13Gi

**Que significa "disponible" y por que puede diferir de "libre"?**

Libre es la memoria que no se usa para nada. Disponible es la que se puede dar a los programas sin problemas, e incluye la cache que Linux libera al momento, por eso suele ser mayor.

## 12. Linux: almacenamiento - `lsblk`

**Disco identificado:** sdd (1T)

**Particion y punto de montaje, si aparecen:** No se muestran particiones, sdd esta montado directamente en el directorio raiz.

**Explicad la diferencia entre disco, particion y punto de montaje:**

El disco es el dispositivo completo, la particion es una division de ese disco (aqui no hay ninguna) y el punto de montaje es la carpeta donde se engancha para poder usarlo. Son discos virtuales de WSL.

## 13. Linux: dispositivos - `lspci` y `lsusb`

**Dispositivo 1 y funcion:** Microsoft Basic Render Driver: grafica virtual que permite a Ubuntu dibujar graficos usando la GPU de Windows.

**Dispositivo 2 y funcion:** Red Hat Virtio 1.0 file system: permite compartir archivos entre Windows y Ubuntu.

**Por que podria no aparecer un componente fisico o mostrarse de otra forma en una maquina virtual?**

lsusb no muestra ningun dispositivo porque WSL no expone el USB del portatil. Una maquina virtual no accede al hardware real, sino a dispositivos virtuales que decide el programa de virtualizacion. Ademas, la fuente de alimentacion o los ventiladores no son dispositivos PCI ni USB.

## 14. Duda tecnica y uso critico de IA

Podeis usar una IA de Internet. No compartais datos personales ni informacion privada del centro. Sin acceso a IA, resolved la duda con una fuente tecnica.

**Herramienta utilizada y fecha:** Gemini 16/11/2026 y Claude 18/11/2026

**Pregunta planteada:**

Ayuda para identificar y leer las marcas de los componentes y Claude a encontrar los datos de arranque y funcionamiento de mi portatil (y definiciones).

**Respuesta resumida y afirmacion concreta que decidisteis comprobar:**

Gemini nos indico la marca y modelo de los componentes y Claude explico los comandos a usar y como interpretar la salida, ademas de explicar varias definiciones de las preguntas.

**Fuente tecnica o prueba utilizada y resultado:** confirmada / corregida / no verificada.

________________________________________________________________________

________________________________________________________________________

## 15. Valoracion y entrega

**Que paso fue mas dificil y como lo resolvisteis?**

Volver a conectar los cables en el mismo orden. Intentamos asegurarnos con fotos, pero ya venian mal colocados desde antes, el maestro tuvo que ayudarnos.

**Que relacion existe entre el montaje y la informacion de Linux? Recordad que son equipos distintos.**

En el montaje trabajamos con componentes fisicos (placa base, memoria...). En Linux vi como el sistema identifica esos mismos tipos de componentes (lscpu -> procesador, lsblk -> almacenamiento). La torre es hardware y mi portatil muestra recursos virtuales WSL.

**Que hariais de otra manera en un proximo montaje?**

Recordar mejor en que orden y lugar se conectan los cables.

Antes de entregar:

- [ ] Ficha completa.
- [ ] Fotos identificadas.
- [ ] Salidas de Linux revisadas.
