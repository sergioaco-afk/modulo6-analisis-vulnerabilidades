# Análisis de vulnerabilidades y explotación

## 1. Introducción

Este proyecto se desarrolla como parte de la actividad M6T1. Metodología de análisis y explotación,
dentro del Módulo 6: Vulnerabilidades.

El objetivo principal es estudiar cómo se analizan las
vulnerabilidades de software, cómo se identifican errores
de memoria y qué herramientas se utilizan durante una
investigación de seguridad.

Para ello, se han realizado diferentes pruebas en un
laboratorio controlado utilizando Kali Linux, programas
desarrollados en C y herramientas de análisis.

## 2. Objetivos del proyecto

Los principales objetivos de este trabajo son:

- Comprender el funcionamiento de las vulnerabilidades
  de tipo Buffer Overflow.
- Analizar binarios mediante herramientas de depuración
  y reversing.
- Investigar vulnerabilidades reales y sus consecuencias.
- Utilizar AFL++ para realizar pruebas de fuzzing.
- Comparar versiones de programas mediante técnicas
  de diffing.
- Describir una metodología de investigación de
  vulnerabilidades desconocidas (0day).

## 3. Entorno de trabajo

Las prácticas se han realizado en un entorno de
laboratorio basado en:

- Sistema operativo: Kali Linux.
- Arquitectura: x86-64.
- Lenguaje de programación: C.
- Compilador: GCC.
- Depurador: GDB.
- Análisis de protecciones: Checksec.
- Fuzzing: AFL++ y AddressSanitizer.
- Análisis estático: objdump y nm.

## 4. Prácticas realizadas

En este proyecto se han desarrollado las siguientes
actividades:

1. Análisis de un programa vulnerable a Buffer Overflow.
2. Corrección del programa y comprobación de resultados.
3. Investigación de la vulnerabilidad CVE-2021-3156.
4. Detección y reproducción de errores mediante AFL++.
5. Análisis de binarios mediante reversing.
6. Comparación de programas mediante diffing.
7. Desarrollo de una metodología de investigación 0day.

## 5. Conclusiones

Este proyecto me ha permitido conocer diferentes
técnicas y herramientas utilizadas en el análisis de
vulnerabilidades, así como comprender la importancia
de identificar, reproducir, corregir y documentar
los errores de seguridad.

## 6. Referencias

Las fuentes técnicas y los recursos utilizados durante
la investigación se recopilarán en este apartado.


## 7. Metodología de trabajo

Para realizar las prácticas se ha utilizado un entorno
de laboratorio basado en Kali Linux, donde se han
desarrollado y analizado diferentes programas en C.

El trabajo se ha organizado en varias fases:

1. Preparación del entorno y comprobación de las herramientas.
2. Creación y análisis de un programa vulnerable.
3. Corrección del error y comprobación de su funcionamiento.
4. Investigación de una vulnerabilidad conocida.
5. Ejecución de pruebas de fuzzing con AFL++.
6. Análisis de binarios mediante reversing.
7. Comparación de versiones mediante diffing.
8. Documentación de los resultados obtenidos.

Todas las pruebas prácticas se han realizado sobre
programas y entornos de laboratorio.

## 8. Análisis de Buffer Overflow

### 8.1. Introducción

Un Buffer Overflow o desbordamiento de búfer es un
fallo de seguridad que se produce cuando un programa
intenta introducir más información de la que puede
almacenar el espacio de memoria reservado.

Este tipo de vulnerabilidad puede provocar errores
de memoria, cierres inesperados del programa y,
en determinadas circunstancias, permitir la ejecución
de código no autorizado.

### 8.2. Desarrollo de la práctica

Para comprender este tipo de vulnerabilidad, he
desarrollado un programa de prueba en lenguaje C
que utiliza la función strcpy() para copiar una
entrada sin comprobar previamente su longitud.

Posteriormente, he analizado el comportamiento
del programa utilizando herramientas como Checksec
y GDB.

### 8.3. Corrección de la vulnerabilidad

Después de analizar el programa vulnerable,
he desarrollado una segunda versión que incorpora
comprobaciones para limitar el tamaño de la entrada.

De esta forma, se evita que se copien datos que
superen la capacidad del búfer.

### Evidencias de la práctica

A continuación se muestran las capturas del desarrollo práctico del análisis de Buffer Overflow, desde la preparación del programa vulnerable hasta la comprobación de la corrección.

**Evidencia 1**

![Captura 1](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155230.png>)

**Evidencia 2**

![Captura 2](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155255.png>)

**Evidencia 3**

![Captura 3](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155345.png>)

**Evidencia 4**

![Captura 4](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155401.png>)

**Evidencia 5**

![Captura 5](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155519.png>)

**Evidencia 6**

![Captura 6](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155534.png>)

**Evidencia 7**

![Captura 7](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155621.png>)

**Evidencia 8**

![Captura 8](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155701.png>)

**Evidencia 9**

![Captura 9](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155739.png>)

**Evidencia 10**

![Captura 10](<evidencias/buffer-overflow/Captura de pantalla 2026-12-02 155759.png>)

## 9. Investigación de una vulnerabilidad real: CVE-2021-3156

### 9.1. Descripción de la vulnerabilidad

CVE-2021-3156, conocida como Baron Samedit, es una
vulnerabilidad que afectó a la herramienta sudo,
utilizada en sistemas Linux y Unix.

Se trata de un desbordamiento de búfer en la memoria
dinámica (Heap-Based Buffer Overflow), relacionado
con el procesamiento de determinados argumentos
de línea de comandos.

Su explotación podía permitir que un usuario local
obtuviera privilegios de administrador sin conocer
la contraseña de otro usuario.

### 9.2. Comprobación de la versión de Sudo

Para estudiar esta vulnerabilidad, he comprobado
la versión de sudo instalada en mi máquina Kali Linux
mediante los siguientes comandos:

- sudo --version
- dpkg-query
- apt-cache policy sudo

Los resultados mostraron que la versión instalada
era 1.9.17p2-1.

Al comparar esta versión con el rango de versiones
upstream afectadas, comprobé que era posterior a
la versión corregida 1.9.5p2.

Por tanto, la versión instalada no se encontraba
dentro del rango upstream afectado por esta
vulnerabilidad.

### 9.3. Consecuencias y medidas correctoras

Esta vulnerabilidad podía comprometer la
confidencialidad, integridad y disponibilidad
del sistema, ya que podía permitir a un usuario
local conseguir privilegios de administrador.

La principal medida correctora consiste en
actualizar sudo a una versión que incorpore
el parche de seguridad correspondiente.

### Evidencias de la práctica

Se incluye la captura de la comprobación de la versión de sudo instalada en el entorno de laboratorio, utilizada para contextualizar el análisis de la vulnerabilidad CVE-2021-3156.

![Comprobación de la versión de sudo](evidencias/evidencias/cve-2021-3156/Cve1.png)


## 10. Fuzzing con AFL++

### 10.1. Introducción

El fuzzing es una técnica de análisis de seguridad
que consiste en introducir automáticamente diferentes
datos de entrada en un programa para detectar errores
o comportamientos inesperados.

Para esta práctica he utilizado AFL++ (American Fuzzy
Lop), una herramienta que permite automatizar este
proceso y detectar posibles vulnerabilidades.

### 10.2. Preparación del entorno

He creado un programa de prueba en lenguaje C
preparado para recibir diferentes entradas.

Posteriormente, he compilado el programa utilizando
AFL++ y AddressSanitizer para instrumentarlo y
facilitar la detección de errores de memoria.

También he creado un archivo inicial de entrada
(seed) que sirve como punto de partida para las
pruebas automatizadas.

### 10.3. Ejecución del fuzzing

He ejecutado una campaña de fuzzing mediante AFL++,
utilizando el programa instrumentado como objetivo
de las pruebas.

Durante la ejecución, la herramienta ha generado
automáticamente diferentes entradas y ha detectado
varios fallos de memoria.

Entre los resultados se ha identificado un fallo
único guardado en el directorio de resultados.

### 10.4. Reproducción y análisis del fallo

Después de localizar la entrada que provocaba el
fallo, he reproducido el problema utilizando
AddressSanitizer.

El análisis detectó un error de tipo
stack-buffer-overflow. El informe indicó que se
intentó realizar una operación de lectura de 70 bytes
sobre un búfer reservado de 32 bytes.

Esta prueba permitió identificar el origen del error
y comprobar la utilidad de AFL++ para detectar
automáticamente problemas de memoria.

### 10.5. Conservación de evidencias

Finalmente, he localizado y guardado el archivo
que provocaba el fallo para conservarlo como
evidencia de la investigación.

También he calculado su hash SHA-256 para
comprobar la integridad del archivo y poder
verificar que no ha sido modificado.

### Evidencias de la práctica

Las siguientes capturas muestran la preparación del entorno de fuzzing, la ejecución de AFL++ y la detección de entradas que provocan fallos en el programa.

**Evidencia 1. Preparación y configuración del fuzzing**

![Preparación de AFL++](evidencias/evidencias/fuzzing-afl/AFL1.png)

**Evidencia 2. Ejecución de AFL++**

![Ejecución de AFL++](evidencias/evidencias/fuzzing-afl/AFL2.png)

**Evidencia 3. Detección de un fallo**

![Detección de fallo con AFL++](evidencias/evidencias/fuzzing-afl/afl3.png)


## 11. Reversing de un binario

### 11.1. Introducción

El reversing es una técnica que permite estudiar
el funcionamiento interno de un programa a partir
de su archivo ejecutable.

En esta práctica he utilizado las herramientas
objdump y nm para analizar los binarios generados
durante los ejercicios anteriores.

### 11.2. Análisis con objdump

He utilizado objdump para visualizar las instrucciones
en ensamblador de la función principal (main).

Este análisis permite observar cómo está construido
el programa y estudiar las instrucciones que ejecuta.

He realizado el análisis tanto del programa vulnerable
como de su versión corregida.

### 11.3. Identificación de símbolos con nm

También he utilizado nm para identificar los símbolos
y las funciones presentes en los ejecutables.

Mediante esta herramienta he podido comprobar
las funciones utilizadas por cada programa y observar
las diferencias entre ambas versiones.

### 11.4. Resultados

El análisis ha permitido estudiar la estructura interna
de los dos binarios y comprender mejor cómo se refleja
en ensamblador el código desarrollado en C.

Estas comprobaciones sirven como preparación para
la siguiente práctica, en la que se compararán
directamente ambos ejecutables mediante diffing.

### Evidencias de la práctica

**Evidencia 1. Análisis con herramientas de reversing**

![Reversing 1](evidencias/evidencias/evidencias/reversing-diffing/Rever1.png)

**Evidencia 2. Inspección del código ensamblador**

![Reversing 2](evidencias/evidencias/evidencias/reversing-diffing/Rever2.png)

**Evidencia 3. Análisis de símbolos y funciones**

![Reversing 3](evidencias/evidencias/evidencias/reversing-diffing/Rever3.png)

## 12. Comparación de binarios mediante Diffing

### 12.1. Introducción

El Diffing es una técnica que permite comparar dos
versiones de un programa para identificar las
diferencias existentes entre ellas.

En esta práctica he comparado el desensamblado
del programa vulnerable con el de su versión
corregida utilizando la herramienta diff.

### 12.2. Comparación de las versiones

El objetivo ha sido identificar los cambios
introducidos durante la corrección del programa.

En el análisis se ha observado que la versión
original utiliza la función strcpy(), que copia
una cadena sin comprobar previamente su longitud.

Por otro lado, la versión corregida incorpora
una comprobación previa mediante strlen()
y realiza la copia utilizando memcpy().

### 12.3. Resultados

La comparación permite observar cómo se ha
modificado el código para evitar el desbordamiento
de búfer identificado en la versión vulnerable.

Esta técnica resulta útil para estudiar las
correcciones de seguridad y comprender qué cambios
se han introducido entre distintas versiones
de un mismo programa.

**Evidencia 4. Comparación de versiones mediante Diffing**

![Diffing 1](evidencias/evidencias/evidencias/reversing-diffing/Dif1.png)

**Evidencia 5. Diferencias entre el programa vulnerable y el corregido**

![Diffing 2](evidencias/evidencias/evidencias/reversing-diffing/Dif2.png)

## 13. Verificación de integridad de las evidencias

### 13.1. Comprobación mediante SHA-256

Durante la práctica he realizado una comprobación
de integridad de los archivos utilizados en la
investigación mediante el algoritmo SHA-256.

Para ello he utilizado la herramienta sha256sum,
que permite calcular una huella digital de los
archivos y comprobar si su contenido se mantiene
sin modificaciones.

### 13.2. Resultados

He comparado los hashes del archivo original
y de la copia conservada como evidencia.

El resultado ha sido coincidente, por lo que
se ha podido verificar que ambos archivos
mantienen el mismo contenido.

Esta comprobación permite conservar las evidencias
de forma fiable durante el proceso de investigación.

## 14. Metodología de investigación de vulnerabilidades 0day

### 14.1. Preparación del entorno

Ante la posibilidad de encontrar una vulnerabilidad
desconocida, comenzaría preparando un entorno
de laboratorio aislado, utilizando máquinas
virtuales y herramientas de análisis.

### 14.2. Identificación y detección de fallos

En primer lugar, seleccionaría el programa que
quiero investigar y estudiaría su funcionamiento.

Posteriormente, utilizaría técnicas de fuzzing
mediante AFL++ para generar entradas automáticamente
y detectar posibles comportamientos inesperados.

### 14.3. Reproducción y análisis

Cuando encontrase un fallo, conservaría la entrada
que lo provoca y trataría de reproducirlo utilizando
herramientas como AddressSanitizer y GDB.

A continuación, utilizaría técnicas de reversing
para estudiar el funcionamiento interno del programa
y localizar el origen del error.

### 14.4. Comparación y corrección

También aplicaría diffing para comparar distintas
versiones del software e identificar posibles
modificaciones relacionadas con la vulnerabilidad.

Finalmente, documentaría los resultados, estudiaría
las posibles medidas correctoras y repetiría las
pruebas para comprobar que el problema se ha
solucionado.

### 14.5. Conclusiones

Durante este proyecto he aplicado este flujo
sobre programas creados expresamente para
el laboratorio.

Esto me ha permitido comprender las técnicas
de investigación, aunque no he descubierto
ni desarrollado un 0day real.
