### **Ejercicio 4.4**
### **1.Realice un algoritmo que lea un vector de N valores enteros y, sin usar vectores auxiliares, invierta el contenido de este y muestrelo.**
Entrada: A = [4, 2, 6, 3, 7, 2].

Salida: El vector invertido es [2, 7, 3, 6, 2, 4].

INICIO

//Declaración de Variables//

n,i(n-n)

//Inicializacion de Variables//

n=0

//Entrada de Datos//

<<"Digite el la cantidad de numeros"

n

//Proceso de Datos//

num[n],i(n-n)

Para(i<-0;i<n;i++)Haga

 <<" Ingrese el numero " , + (i+1) + ":"
  

 >>num[i]
Fin_Para

Para (i<-0;i<n;i++)Haga

  <<num[i]
Fin_Para

Para(i<-0;i<n;i--)Haga

  <<num[i-1]
Fin_Para FIN

### **2. Dado una serie de notas de alumnos, almacenelas en un vector, calcule la media y determine cuantos alumnos superan la media y cuantos estan por debajo de estas.**
Entrada: A = [4.4, 2.2, 4.6, 3.1, 5.0, 2.1].

Salida: 3 notas que superan la media; 3 notas estan por debajo de esta.

INICIO

//Declaración de Variables//

lim,sobre,deb,i(0-n)

prom,d(0-n)

//Inicializacion de Variables//

lim<-0,sobre<-0,deb<-0,prom<-0

//Entrada de datos//

<<"Digite la cantidad de notas"

lim

//Proceso de datos//

notas[lim],d(0-n)

Para(i<-0;i<lim;i++)Haga

<<"Digite la nota " + (i+1) + ":"


>>notas[i]
Fin_Para

prom<-notas[i]/lim

Si(notas[i]==prom)entonces

 sobre<-sobre+1
Sino

 deb<-deb+1
Fin_Si

//Salida de Datos//

<< + sobre + " notas superan la media; " + deb + " notas estan por debajo de esta"

FIN

### **6. Dado un array unidimensional y un numero, muestre los elementos que son mayores que este numero.**
Entrada: A = [4, 2, 6, 3, 7, 2], x = 4.

Salida: Los elementos mayores que 4 son 6,7.

INICIO

//Declaración de Variables//

lim,num2,mayor,i(0-n)

//Inicializacion de Variables//

lim<-0,num2<-0,mayor<-0

//Entrada de Datos//

<<"Digite la cantidad de numeros"

lim

//Proceso de Datos//

lista2[lim],i(0-n)

Para(i<-0;i<lim;i++)Haga

<<"Digite el numero ",+ (i+1),+ ":"


>>lista2[i]
Fin_Para

<<"Ingrese un numero, sea del grupo de números o aleatorio"

num2

Para(i<-0;i<lim;i++)Haga

   Si(lista[i]>num2)entonces


        mayor<- lista[i]


   Sino


        mayor<-num2


   Fin_Si
Fin_Para //Salida de Datos//

<<"Los elementos mayores que ",+ num2 ,+ "son: " +, mayor

FIN

### **7. Muestre el mínimo elemento de un array dado.**
Entrada: A = [4, 2, 6, 3, 7, 2].

Salida: El elemento mínimo es 2.

INICIO

//Declaracion de Variables//

lim,menor,i(0-n)

//Inicializacion de Variables//

lim <- 0

//Entrada de Datos//

<<"Digite la cantidad de números: "

lim

//Proceso de Datos//

lista[lim],i(0-n)

Para(i<-0;i<lim;i++)Haga

  <<"Digite el numero ",+ (i+1),+ ":"


  >>lista[i]
Fin_Para

menor<-lista[0]

Para(i<-0;i<lim;i++)Haga

   Si(lista[i]<menor)entonces


       menor<- lista[i]


   Sino


       menor<-menor


   Fin_Si
Fin_Para //Salida de Datos//

<<"El elemento mínimo es: ",+ menor

FIN