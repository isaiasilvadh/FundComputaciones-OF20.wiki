### **b) Proc**
Entero: i, j, k

Para(i = 3, 1,−1)Haga

Para(j = 1, i, 1)Haga

  Para(k = i, j,−1)Haga 


  Escriba i,j,k


  Fin Para
Fin Para Fin Para

Fin proc

SALIDA: 313 312 311 323 322 333 212 211 222 111

### ** 23. Escriba instrucciones Para individuales para los siguientes casos:**
###  **a) Al usar un contador i que tiene valor inicial de 1, un valor final de 20 y un incremento de 1.**
Para(int i = 1, i<=20 , i++){

<<i

}

### **b) Al usar un contador i cuenta que tiene un valor inicial de 1, un valor final 20 y un incremento de 2.**
Para(int i = 1, i<=20 , i=i+2){

<<i

}

### **c) Al usar un contador j que tiene un valor inicial de 1, un valor final de 100 y un incremento de 5.**
Para(int j = 1, i<=100 , i=i+2){

<<i

}

### **d) Al usar un contador i cuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -1.**
Para(int i = 20, i<=1 , i--){

<<i

}

### **e) Al usar un contador i cuenta que tiene valor inicial de 20, un valor final de 1 y un incremento de -2.**
Para(int i = 20, i<=1 , i=i-2){

<<i

}

### **f) Al usar un contador cuenta que tiene valor inicial de 1.0, un valor final de 16.2 y un incremento de 0.2.**
Para(int i = 1.0, i<=16.2 , i=i+0.2){

<<i

}

### **g) Al usar un contador xcnt que tiene valor inicial de 20.0, un valor final de 10.0 y un incremento de -**
Para(int xcnt = 20.0, i<=10.0 , i--){

<<i

}

### **25. Determine el valor de la variable total después que se ejecuta cada uno de los siguientes ciclos.**
### **a) Proc**
Entero: total, i

total ← 0

Para(i = 1, 10, 1)Haga

total ← total + 1 Fin Para

Fin proc

SALIDA: 1 2 3 4 5 6 7 8 9 10

b) Proc
Entero: total, cuenta

total ← 1

Para(cuenta = 1, 10, 1)Haga

total ← total ∗ 2 Fin Para

Fin proc

SALIDA: 2 4 8 16 32 64 128 256 512 1024

c) Proc
Entero: total, i

total ← 0

Para(i = 10, 15, 1)Haga

total ← total + i Fin Para

Fin proc

SALIDA: 10 21 33 46 60 75

d) Proc
Entero: total, i

total ← 50

Para(i = 1, 10, 1)Haga

total ← total − 1 Fin Para

Fin proc

SALIDA: 49 48 47 46 45 44 43 42 41 40

e) Proc
Entero: total, icnt

total ← 1

Para(icnt = 1, 8, 1)Haga

total ← total ∗ icnt

Fin Para Fin proc

SALIDA: 1 2 6 24 120 720 5040 40320

**f) Proc **

Entero: total, j

total ← 1.0

Para(j = 1, 5, 1)Haga

total ← total/2.0 Fin Para

Fin proc

SALIDA: 0.5 0.25 0.125 0.0625 0.03125

### **27. Escriba un algoritmo que calcule y visualice el mas grande, el mas pequeño y la media de N números. El valor de N se solicitará al principio del algoritmo y los números serán introducidos por el usuario.**
*Entrada: 1 2 3 2 3 5

Salida: Media: 2.66, Mayor: 5, Menor: 1

INICIO

//Declaración de Variables//

n,num,ma,me ,i(0-n)

suma,prom,d(0-n)

//Inicialización de Variables//

n<-0;num<-0;ma<-999999999;me<-(-999999999);suma<-0;prom<-0

//Entrada de datos//

<<"Ingrese la cantidad de numeros:"

<<n

//Proceso de datos//

Para(int i=0;i<n;i++)Haga

<<"Ingrese el numero " + (i+1) + ":"

num

suma=suma+num

Si(num<ma)entonces

 ma=num
Fin_Si

Si(num>me)entonces

 me=num
Fin_si Fin_Para

prom= suma/num

//Salida de Datos//

<<"Media = " + pro

<<"Numero mayor =" + ma

<<"Numero menor =" + me

FIN

### **29. Calcule el factorial de un numero leído utilizando las sentencias Mientras que y Para.**
Entrada: 5

Salida: 120

INICIO

//Declaración de Variables//

n,fact,c,d(0-n)

//Inicializacion de Variables//

n<- 0;fact<-1,c<-1

//Entrada de datos//

<<"Ingrese el numero: "

n

//Proceso de datos//

Mientras (c<=n) Hacer

fact<-fact*c

c<-c+1

Fin_Mientras

//Salida de Datos//

<<"EL factorial es : " + fact

FIN

### **36. Construya un algoritmo que reciba como datos de entrada n numeros enteros y regrese como dato de salida el mayor de estos numeros.**
Entrada: 4 6 2 7 3

Salida: El numero mayor es: 7

INICIO

//Declaración de Variables//

cant,num,ma, i(0-n)

//Inicializacion de Variables//

cant<-0;num<-0;ma<-(-99999999)

//Entrada de Datos//

<<"Ingrese la cantidad de numeros:"

<<cant

//Proceso de Datos//

Para(i=0;i<cant;i++)Haga

<<"Ingrese el numero + (i+1) + ":"

num

si(num>ma)entonces

ma=num

Fin_si Fin_Para

//Salida de Datos//

<<"El numero mayor es : " + ma

FIN