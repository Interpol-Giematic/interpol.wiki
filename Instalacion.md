Instalación en Linux (Debian):

- Descargar la libreria Giematic-interpol:

`wget -c https://github.com/Interpol-Giematic/interpol/blob/master/giematic/usr/share/maxima/5.35.1/share/giematic/interpol_giematic.mac`

- Es necesario tener instalado Maxima 5.35.1: 

`sudo apt-get install maxima`

- Instalación de la libreria:

`sudo mkdir /usr/share/maxima/5.35.1/share/giematic/`

`sudo cp interpol_giematic.mac /usr/share/maxima/5.35.1/share/giematic/`

- A partir de ahora ya puedes cargar la libreria siempre que quieras ejecutando desde Maxima:

`load(interpol_giematic);`
