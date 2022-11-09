Esta es la función central del programa, en esta es que se realiza todo el proceso de lectura de una imagen en formato BMP, su procesamiento, almacenamiento en vectores, posteriormente aplicación del efecto espejo y finalmente la escritura de la nueva imagen en u nuevo archivo.

Lo primero que hace esta función es establecer cual es el nombre del archivo de la imagen BMP y cual será el nombre de la imagen en la que realizará la escritura de la información, para esto se utiliza el numero del thread al que se le asigno la tarea, esto es de utilidad ya que todas las imágenes se encuentran guardadas con el formato "image(numero de imagen)", de la misma manera usando esta misma técnica nos permite generar los archivos con el siguiente formato de nombre: "output_(numero de imagen)". 

Se generan apuntadores a estos 2 archivos asignando al primero como de la lectura, mientras que el segundo se le especifica que es un archivo de escritura (esto con los parámetros "rb" y "wb" respectivamente).

```c
    char inputImageName [16];
    snprintf(inputImageName, 16, "image%i.bmp", omp_get_thread_num()+1);
    char outputImageName[16];
    snprintf(outputImageName, 16, "output%i.bmp", omp_get_thread_num()+1);
    
    
    FILE *inputImage; 
    inputImage = fopen(inputImageName,"rb");    //Imagen original a transformar
    FILE *outputImage;
    outputImage = fopen(outputImageName,"wb");    //Imagen transformada
```
Se establecen variables que nos ayudaran para el procesamiento de la información de la imagen, estos son: largo y  ancho de la imagen, los 3 colores que componen la información de la imagen y los vectores de tipo apuntador que almacenaran la información de la imagen, se usan 2 vectores para así tener almacenada la información original de la imagen y de su versión espejeada.
Se establece la cabecera a una nueva imagen usando un vector llamado "xx", este vector también nos sirve para determinar el largo y el ancho de la imagen.

```c
long ancho, alto;
    unsigned char r, g, b;  
    unsigned char* arr_in;
    unsigned char* arr_out;         

    unsigned char xx[54];
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(inputImage);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto  = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
```

Establecemos el tamaño de los vectores apuntadores utilizando los parámetros de largo y ancho:
```c
 arr_in = (unsigned char*)malloc(ancho*alto*3*sizeof(unsigned char));
 arr_out = (unsigned char*)malloc(ancho*alto*3*sizeof(unsigned char));
```

Realizamos la lectura de la imagen de entrada mediante un ciclo while, en el interior de este ciclo se va almacenando la información en los 2 vectores de tipo apuntadora para posteriormente poder aplicar el efecto espejo, el obtener la información se hace mediante la función "fgetc".
Se establece el padding de las imágenes en caso de que exista, en este proyecto ninguna de las imágenes tiene padding ya que todas cumplen con las mismas medidas de 2048x2048 pixeles.

```c
 int padding= 0;
    int j= 0;
    while(!feof(inputImage)){
        arr_in[j] = fgetc(inputImage);
        arr_out [j] = arr_in [j];
        j++;
    }
    padding = ancho%4;
```

Utilizando 2 ciclos for anidados se realiza todo el proceso de intercambio de información, esto utiliza los 2 vectores de tipo apuntador sustituyendo la información del vector de salida, los primeros datos del vector de salida son los últimos datos del vector de entrada (esto es así para poder realizar el efecto espejo), este proceso se ajusta para que al cambiar la posición de la información cada color coincida con su "lugar" correspondiente.

```c
for(int i = 0; i < alto; i++){
        for(int j = 0; j < (ancho*3); j+= 3){
            arr_out [(i*((ancho*3)+padding))+j-3] = arr_in [(i*((ancho*3)+padding))+ (ancho*3) - j];
            arr_out [(i*((ancho*3)+padding))+j-4] = arr_in [(i*((ancho*3)+padding))+ (ancho*3 )- j - 1];
            arr_out [(i*((ancho*3)+padding))+j-5] = arr_in [(i*((ancho*3)+padding))+ (ancho*3) - j - 2];
        }
    }
```

Finalmente se realiza la escritura de la nueva información en el archivo de salida, originando así la nueva imagen con el efecto de espejo, esto se realiza mediante un ciclo for y la función "fputc" utilizando la información previamente obtenida del vector de tipo apuntador de salida.
```c
 for(int i = 0; i < ancho*alto*3; i++){
        fputc(arr_out[i], outputImage);
    }
    fclose(inputImage);
    fclose(outputImage);
```

Debido a que esta  función se encuentra dentro de una zona de paralelización este proceso se realiza de manera simultanea 20 veces. Los resultados de este proyecto se pueden observar en el documento PDF "Resultados".