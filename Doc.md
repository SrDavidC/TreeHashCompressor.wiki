# ¿Cómo funcionan los archivos de compresión?
Primero hay que saber que casi todo lo que se transmite por internet está comprimido, así se logra una optimización en la velocidad. Esto nos indica que con "comprimir" un archivo con una aplicación cómo 7zip, winrar, etc. No es la única forma en las que las computadoras comprimen un conjuntos de datos(bytes).
Importante saber que hay compresión con pérdida y sin pérdida, dependiendo en lo que utilicemos funsionan los dos. 
La clave de las compresiones está en la redundancia de los datos.

# ¿Por qué es importante?
La principal ventaja corresponde a la reducción en el uso del hardware y en el envío de datos. Por lo que se utiliza para necesitar menos cantidad de datos en almacenamiento y menos tiempo de envío por consumo de ancho de banda.

# Tipos de compresión 
Cómo se dijo enteriormente esta la compresion con pérdida y **sin pérdida**.
En nuestro proyecto hablaremos del último mencionado.
Los formatos más conocidos son: .zip, .rar, .7zip, tar(y sus variantes).
Y cada uno de ellos usan algoritmos de compresión sin pérdida.
## Lossless vs Lossy Compression
_**Lossless Compression:**_ Removes bits by locating and removing statistical redundancies. Because of this technique, no information is actually removed. Lossless compression will often have a smaller compression ratio, with the benefit of not losing any data in the file. This is often very important when needing to maintain absolute quality, as with database information or professional media files. Formats such as FLAC and PNG offer lossless compression options.

_**Lossy Compression:**_ Lowers size by deleting unnecessary information, and reducing the complexity of existing information. Lossy compression can achieve much higher compression ratios, at the cost of possible degradation of file quality. JPEG offers lossy compression options, and MP3 is based on lossy compression.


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


