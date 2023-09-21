Para poner en marcha estas ideas iniciales, lo primero que se necesita que funcione correctamente es el reconocimiento por voz 
de la Raspberry Pi, para ello lo primero que se necesita es tener instalada la versión de Python 3.7.3, ya que la anterior es demasiado antigua para los paquetes que se necesitan instalar, si no la tienes instalada usa este comando:

```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10
```
Para instalar todos los paquetes necesarios es importante recalcar que la Raspberry Pi debe estar conectada a Internet, ya que sino dará problemas a la hora de instalarlos.

El primer paquete sería el de reconocimiento por voz(SpeechRecognition), para instalarlo:

```
pip install SpeechRecognition
```
Con este paquete sólo se puede capturar audio de grabaciones pero no a través de micrófonos que es lo que se está buscando en este apartado, para ello se necesita el paquete pyaudio:

```
sudo apt-get install python-pyaudio python3-pyaudio
```

Finalmente, se necesitará un último paquete para que los datos obtenidos a través del micrófono se envíen a la API de Google y los pueda 
reconocer. En la mayoría de Linux ya está instalado este paquete pero en la Raspberry no, para instalarlo:

```
sudo apt-get install flac
```

Si se ejecutan los programas de prueba en el entorno de programación Thonny Python IDE, se observa que es capaz de reconocer lo que 
se envía a través del micrófono pero con multitud de warnings y errores, esto se debe a lo ya explicado previamente y que en 
comparación con el entorno Python 3(IDLE), es menos conveniente ya que en este último no da ningún tipo de problemas como se 
puede observar en la siguientes imágenes:   

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/Thonny_Python_IDE)



![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/Python_3_IDLE)

Otro aspecto a tener en cuenta es sobre que pasa si el micrófono no detecta con exactitud lo que se desea decir, en este caso o 
si detecta mucho ruido, saltará una excepción sobre que no se ha podido realizar la traducción en la API de Google, por lo que será importante manejar esta excepción en este tipo de casos como se puede apreciar en el segundo programa. En el resto de casos en los que
sí consiga realizar la traducción, se indicará su respectiva probabilidad de acierto y si supera dicho umbral se imprimirá por pantalla.
Hay casos en los será necesario repetir el comando por voz varias veces ya que puede que en algunas ocasiones lo detecte con un umbral bajo.     

Si no se dispone de conexión a Internet, no funcionarán los programas de prueba, es decir, no se realizará la traducción del comando por voz y se imprimirá como que hay ruido, ya que se necesita la API de Google para reconocer los comandos envidados a través del micrófono.

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/ruido)


Si con todo esto no se obtiene ningún resultado, es recomendable usar alsamixer en el terminal con el cual se podrá cambiar las configuraciones del micrófono presionando el F6, ya que puede que se tenga seleccionada otra entrada que no sea la de nuestro micrófono o que los niveles de audio del mismo estén muy bajos.


![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/alsamixer1)
![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/alsamixer2)









