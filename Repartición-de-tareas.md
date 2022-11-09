Se menciono anteriormente, este programa usa una zona de paralelización, para esto utilizamos las lineas:
```c
    omp_set_num_threads(NUM_THREADS);
    #pragma omp parallel
```
La zona de paralelización se encuentra dentro de la función main del  programa. El parámetro "NUM_THREADS" es un valor establecido como 20, esto se decidió así para que en la zona de paralelización el procesamiento de todas las imágenes se hiciera de manera simultanea y cada una tuviera un thread particular que hiciera este procesamiento.

A cada thread se le asigna la tarea de realizar la función "createImage" que consiste en todo el proceso de lectura de datos a partir de una imagen de tipo BMP hasta la aplicación del efecto espejo