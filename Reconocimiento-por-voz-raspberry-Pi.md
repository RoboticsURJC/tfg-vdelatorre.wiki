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

Si no se dispone de conexión a Internet, no funcionarán los programas de prueba.

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/Thonny_Python_IDE)

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/Python_3_IDLE)

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imagénes/ruido)

![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/alsamixer1)
![](https://github.com/RoboticsURJC/tfg-vdelatorre/blob/main/Imágenes/alsamixer2)









