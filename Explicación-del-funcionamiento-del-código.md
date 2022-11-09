El código utiliza una zona de paralelización para realizar el efecto espejo a 20 fotos mayores de 2000 pixeles por lado al mismo tiempo, parea esto se creo una función, esta función es llamada en la zona de paralelización y usando Threads es que se modifican los diferentes archivos (imágenes BMP).

La función se encarga de leer el archivo BMP, almacena estos datos en vectores apuntadores, y mediante estos vectores, el programa es capaz de crear el efecto espejo en las imágenes. 

