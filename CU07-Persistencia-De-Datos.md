### Identificacion

| Campo | Información |
|---------|-----------|
| Nombre | Persistencia de datos | 
| Descripcion | Agrega un boton que permite persistir los siguiente datos: nombre de la persona que realiza el pedido, número de mesa,  productos solicitados por cantidad, precio por unidad de comida/bebida, total a pagar, impuesto y propina |
| Datos Entrada | nombre de la persona que realiza el pedido, número de mesa,  productos solicitados por cantidad, precio por unidad de comida/bebida, total a pagar, impuesto y propina |
| Datos Salida | Archivo tipo .txt con los siguientes datos: nombre de la persona que realiza el pedido, número de mesa,  productos solicitados por cantidad, precio por unidad de comida/bebida, total a pagar, impuesto y propina|
| Actor | Leonel Alejandro Cabanzo |
| Requerimiento Base | RQ05 |
| Precondicion | N/A |
| Poscondicion | N/A |
| Mock Up | ![Mock-up Pantalla bienvenida (6)](https://user-images.githubusercontent.com/79289646/118178752-feeb6380-b3f9-11eb-9219-18ebb0a29d6a.png) |
 
### Flujo

| Autor | Sistema |
|---------|-----------|
| 1.Presionar el boton "guardar" | 2. Guardar los datos en un archivo .txt  |


### Excepciones

| Paso | Solucion |
|---------|-----------|
| Uno o mas campos estan vacios | No se llenaron los campos correctamente|
|  | Mostrar un mensaje que diga: "uno o mas campos vacios"|