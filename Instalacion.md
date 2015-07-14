### Instalación en Linux (Debian):
********************************

- Requisitos:
-- Disponer de Maxima instalado en el equipo (versión 3.5.1 o superior):
`sudo apt-get install maxima`

* Instalación:

1.-Descargar la libreria Giematic-interpol:

`wget -c https://github.com/Interpol-Giematic/interpol/blob/master/src/interpol_giematic.mac`

2.-Copiar la libreria junto con la libreria nativa de maxima numeric:

`sudo cp interpol_giematic.mac /usr/share/maxima/<version>/share/numeric/`


### Instalación en Windows:
********************************

- Requisitos:
-- Disponer de Maxima instalado en el equipo. Nosotros hemos utilizado [Maxima 5.31.2](http://sourceforge.net/projects/maxima/files/Maxima-Windows/5.31.2-Windows/maxima-5.31.2.exe/download)

- Instalación:

1.-Descargar la libreria [Giematic-interpol](https://github.com/Interpol-Giematic/interpol/archive/master.zip)

2.-Descomprimir el fichero zip. Puedes encontrar la librería en `interpol-master / src / interpol_giematic.mac`

3.-Copiar la librería interpol_giematic.mac en el directorio de Maxima. 
Directorios predeterminados:

***
**Windows(32 bits):**

`C:\Program Files\Maxima-<version>share\maxima\<version>\share\numeric`

Sustituir "<version>" por el número de versión.
Por ejemplo, para Maxima 5.31.2: 

`C:\Program Files\Maxima-5.31.2\share\maxima\5.31.2\share\numeric`

**Windows(64 bits):**

`C:\Program Files (x86)\Maxima-<version>share\maxima\<version>\share\numeric`

Sustituir "<version>" por el número de versión.
Por ejemplo, para Maxima 5.31.2: 

`C:\Program Files (x86)\Maxima-5.31.2\share\maxima\5.31.2\share\numeric`




## Cómo usar la libreria:

************************

1.-Una vez instalada, cargarla en maxima con el siguiente comando:
`load(interpol_giematic);`

2.-Hora de Interpolar (y/o Extrapolar)!
