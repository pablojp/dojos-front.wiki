# Listado de tarjetas de crédito de un usuario

Se requiere crear una pantalla de una aplicación web donde el usuario pueda cargar un listado de tarjetas de crédito, guardarlas en un almacenamiento local al browser y permitir a medida que el usuario lo requiera, agregar más tarjetas al listado.
Luego de guardados los datos, al listarlos no deben mostrarse los datos del código CVC ni los 12 primeros dígitos del numero de tarjeta. 
El listado debe tener un botón para agregar una nueva tarjeta y un botón en cada elemento del listado para eliminarlo.
El listado debe estar ordenado en forma ascendente según el orden de carga, donde el primer elemento cargado se encuentre arriba, y el ultimo abajo de todo el listado.
El listado no posee paginado alguno.

### Datos de tarjeta a cargar

* Nombre del titular (50 caracteres alfanuméricos)
* Número (16 caracteres numéricos)
* Fecha de expiración (mes y año - mm/yy)
* Código CVC (entre 3 y 4 dígitos)
* Empresa (lista con los elementos Visa, Mastercard, American Express, Naranja)


### Datos del listado a mostrar

* Empresa
* Numero de tarjeta (últimos 4 números)
* Fecha de expiración


## Wireframes

![image](https://user-images.githubusercontent.com/1110934/102580950-5b15ba00-40de-11eb-8fc1-0d17c867437e.png)
![image](https://user-images.githubusercontent.com/1110934/102580986-6cf75d00-40de-11eb-81df-d30147a33467.png)



## Objetivos del ejercicio

Tiempo estimado:  1 hora

### Etapa 1
- Análisis previo del requerimiento.
- Identificación de componentes a desarrollar.
- Listado de casos de uso a tener en cuenta.
- Desarrollar las funcionalidades basados en el análisis previo, poniendo foco en respetar el principio KISS.
- Es deseable la utilización de funcionalidades de ES6 y hooks de React.
- Cobertura de test funcionales de 100% basados en react test library.

### Etapa 2
- Revisar y analizar el código desarrollado


## Links de referencia

Principio KISS
* https://manuelzapata.co/principio-kiss-keep-it-simple-stupid/ 
* https://www.youtube.com/watch?v=nzWRAKmc3Ng 
