<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/jovic/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/jovic/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl64
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	border:.5pt solid windowtext;
	background:black;
	mso-pattern:black none;}
.xl65
	{color:white;
	font-size:12.0pt;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	background:black;
	mso-pattern:black none;}
.xl66
	{color:white;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	background:black;
	mso-pattern:black none;}
.xl67
	{color:white;
	font-size:12.0pt;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	background:black;
	mso-pattern:black none;}
.xl68
	{color:white;
	font-family:"Aptos Narrow";
	mso-generic-font-family:auto;
	mso-font-charset:1;
	background:black;
	mso-pattern:black none;}
.xl69
	{color:white;
	font-size:12.0pt;
	font-weight:700;
	background:black;
	mso-pattern:black none;}
.xl70
	{color:white;
	background:black;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:black;
	border:.5pt solid black;}
.xl72
	{color:black;
	border:.5pt solid black;
	white-space:normal;}
.xl73
	{color:white;
	background:black;
	mso-pattern:black none;}
.xl74
	{color:black;
	background:black;
	mso-pattern:black none;}
.xl75
	{color:black;
	text-align:left;
	border:.5pt solid black;}
.xl76
	{color:black;
	background:black;
	mso-pattern:black none;
	white-space:normal;}
.xl77
	{color:white;
	font-size:12.0pt;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	background:black;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">

<div ccp_infra_version=3 ccp_infra_timestamp=1712422484796 ccp_infra_user_hash=884721225
ccp_infra_copy_id=5d059d33-7594-4182-a217-0f28389f977f data-ccp-timestamp=1712422484796>


Indice | la   declaración de variables se refiere al proceso mediante el cual se le informa   al compilador sobre la existencia y el tipo de variables que se utilizarán
-- | --
  | en el programa fuente.   Esta información es crucial para que el compilador pueda asignar   correctamente espacio en la memoria y generar el código objeto   correspondiente.
  |   |   |   |  
Categoria | variables | Descripción | Tipo | Ejemplo Valores predeterminados
Vehículos | Modelo Vehículo | El modelo del   vehiculo(coche, camión, moto) | String (cadena) | "moto"
  | Color Vehículo | El color del vehículo | String (cadena) | "Rojo"
  | Posición   Vehículo | La   posición actual del vehículo en el mapa del juego | String   (cadena) | (X:   100, Y: 50, Z:75)
  | Estado Vehículo | El   estado del vehículo(dañado, destruido, etc.) | String (cadena) | "Dañado"
  | Propiedad   Vehículo | El   propietario del vehículo en el juego | String   (cadena) | Referencia   a un objeto personaje.
  |   |   |   |  
Personajes | Nombre personaje | El nombre del personaje | String (cadena) | "Jhon"
  | Salud personaje | La   cantidad de salud del personaje | Integer | 100
  | dinero personaje | La   cantidad de dinero que tiene el personaje | Decimal | 1000.5
  | habilidades   personaje | Las   habilidades o atributos del personaje | Lista<String> | ["Conducir",   "disparar"]
  | nivel búsqueda | El   nivel de busqueda actual del personaje por parte de la policía en el juego. | Integer | 3
  |   |   | 4 |  
Ubicaciones: | Nombre ubicación | El nombre de la   ubicación | String (cadena) | "casa"
  | Coordenadas ubicación | Las   coordenadas en el mapa del juego | String (cadena) | (X: 50, Y: 75, Z:25)
  | descripción   ubicación | Una   descripción breve de la ubicación | String (cadena) | "Tienda de   armas"
  | tipo ubicación | El   tipo de ubicación(casa, tienda, garaje, etc) | String (cadena) | "Tienda"



</body>

</html>
[Indice](https://github.com/Luisaguilarv/Compiladores/wiki/_new#RANGE!A1)	la declaración de variables se refiere al proceso mediante el cual se le informa al compilador sobre la existencia y el tipo de variables que se utilizarán			
	en el programa fuente. Esta información es crucial para que el compilador pueda asignar correctamente espacio en la memoria y generar el código objeto correspondiente.			
				
Categoria	variables	Descripción	Tipo	Ejemplo Valores predeterminados
Vehículos	Modelo Vehículo	El modelo del vehiculo(coche, camión, moto)	String (cadena)	"moto"
	Color Vehículo	El color del vehículo	String (cadena)	"Rojo"
	Posición Vehículo	La posición actual del vehículo en el mapa del juego	String (cadena)	(X: 100, Y: 50, Z:75)
	Estado Vehículo	El estado del vehículo(dañado, destruido, etc.)	String (cadena)	"Dañado"
	Propiedad Vehículo	El propietario del vehículo en el juego	String (cadena)	Referencia a un objeto personaje.
				
Personajes	Nombre personaje	El nombre del personaje	String (cadena)	"Jhon"
	Salud personaje	La cantidad de salud del personaje	Integer	100
	dinero personaje	La cantidad de dinero que tiene el personaje	Decimal	1000.5
	habilidades personaje	Las habilidades o atributos del personaje	Lista<String>	["Conducir", "disparar"]
	nivel búsqueda	El nivel de busqueda actual del personaje por parte de la policía en el juego.	Integer	3
			4	
Ubicaciones:	Nombre ubicación	El nombre de la ubicación	String (cadena)	"casa"
	Coordenadas ubicación	Las coordenadas en el mapa del juego	String (cadena)	(X: 50, Y: 75, Z:25)
	descripción ubicación	Una descripción breve de la ubicación	String (cadena)	"Tienda de armas"
	tipo ubicación	El tipo de ubicación(casa, tienda, garaje, etc)	String (cadena)	"Tienda"