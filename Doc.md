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

# Ejemplo de compresión:

**_uncompressed_**

That Sam-I-Am! <br>
That Sam-I-Am! <br>
I do not like that Sam-I-Am! <br>
Do you like green eggs and ham? <br>
I do not like them, Sam-I-Am! <br>
I do not like green eggs and ham! <br>
Would you like them here or there? <br>
I would not like them here or there. <br> 
I would not like them anywhere. <br>
I do not like green eggs and ham. <br>
I do not like them, Sam-I-Am. <br>

Total Characters = 322

_**Compressed**_

1=hat <br>
2=Sam-I-Am <br>
3=I do not like <br> 
4=green eggs and ham <br> 
5=you like <br> 
6=here or there <br> 
7=I would not like them <br>

T1 2! <br>
T1 2! <br>
3 t1 2! <br>
Do 5 4? <br>
3 4! <br>
Would 5 them 6? <br>
7 6. <br>
7 anywhere. <br>
3 4. <br> 
3 them, 2. <br>

Total Characters = 186. <br>

Compression rate = 58%. Would almost certainly get much better as you go throughout the story <br>

Source: https://www.quora.com/How-does-an-RAR-file-work - Ethiel Garcia <br>


# Apéndice
<a name=»item1″></a> 
Compresión sólida: comprime todos los archivos seleccionados en uno solo 


