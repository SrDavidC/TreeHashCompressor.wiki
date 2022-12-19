# ¿Cómo funcionan los archivos de compresión?
Primero hay que saber que casi todo lo que se transmite por internet está comprimido, así se logra una optimización en la velocidad. Esto nos indica que con "comprimir" un archivo con una aplicación cómo 7zip, winrar, etc. No es la única forma en las que las computadoras comprimen un conjuntos de datos(bytes).
Importante saber que hay compresión con pérdida y sin pérdida, dependiendo en lo que utilicemos funsionan los dos. 
La clave de las compresiones está en la redundancia de los datos.

# Tipos de compresión 
Cómo se dijo enteriormente esta la compresion con pérdida y **sin pérdida**.
En nuestro proyecto hablaremos del último mencionado.
Los formatos más conocidos son: .zip, .rar, .7zip, tar(y sus variantes).
Y cada uno de ellos usan algoritmos de compresión sin pérdida.

# Tipos de algoritmos
## Algoritmo de Huffman(zip)
Usa la Deflación cómo método para comprimir de descomprimir.
Los zip están comprimidos usando este tipo de algoritmo. 

## Algoritmo LZSS(rar)
Basado en LZ77.
Es más efectivo que el zip en la tasa de compresión, por la [compresión sólidad](#item1) 
Funcionamiento en el video de EzeSoler, todo el crédito a él. [Aquí](https://www.youtube.com/watch?v=y3xSuPDvpOE)

## LZMA(7zip)
Está hecho a partir del LZ77.
La gran diferencia es que es opensource.

## LZW(gif)

## LZ78


# Apéndice
<a name=»item1″></a> 
Compresión sólida: comprime todos los archivos seleccionados en uno solo 


