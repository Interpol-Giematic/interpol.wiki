* Instalación en Linux (Debian):
********************************

- Requisitos:
-- Maxima instalado en el equipo (version 3.5.1 o superior):
sudo apt-get install maxima`

- Instalación:


**Linux:**

1.- Descargar la libreria Giematic-interpol:

`wget -c https://github.com/Interpol-Giematic/interpol/blob/master/giematic/usr/share/maxima/5.35.1/share/giematic/interpol_giematic.mac`

- Copiar la libreria junto con la libreria nativa de maxima numeric:

sudo cp interpol_giematic.mac /usr/share/maxima/<version>/share/numeric/`


**Windows:**

- Instalación (Windows):
Copiar la librería interpol_giematic en `C:\ProgramFiles\Maxima-[versión]\share\maxima\[versión]\share\numeric`

Ejemplo, para la versión de maxima 5.31.2:
`C:\ProgramFiles\Maxima-5.31.2\share\maxima\5.31.2\share\numeric`
* Cómo usar la libreria:
************************
1.- Desde maxima, carga la libreria:
`load(interpol_giematic);`

2.- Ya está cargada y puedes usar su impresionante funcionalidad!