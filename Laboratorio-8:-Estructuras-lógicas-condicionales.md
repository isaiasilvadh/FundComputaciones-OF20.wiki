### *3.10 Ejercicios propuestos*

10.1 Condicionales

**Ejercicio a**

* **Declaración de Variables**

a, i(0-n)

* **Inicialización de Variables**

a<-0

* **Entrada de datos**

Inicio

<<"Ingrese el valor del angulo"

a

Si (a==90)entonces

<<"El ángulo es un ángulo recto"

SiNo

<<"El ángulo no es un ángulo recto"

Fin_si

Fin

**Ejercicio b**

* **Declaración de Variables**

t, d(o-n)

* **Inicialización de Variables**

t<-0

* **Entrada de datos**

Inicio

<<"Ingrese la temperatura"

t

Si (t>100)entonces

<<"Arriba del punto de ebullición del agua"

SiNo

<<"Abajo del punto de ebullición del agua"

Fin_si

Fin

**Ejercicio c**

* **Declaración de Variables**

n, sumpos, sumneg, i(0-n)

* **Inicialización de Variables**

n<-0, sumpos<-0, sumneg<-0

* **Entrada de datos**

Inicio

<<"Ingrese el 1er numero"

n

<<"Ingrese el 2do numero"

sumpos

<<"Ingrese el 3er numero"

sumneg

Si(n>0)entonces

n<-n+sumpos

SiNo

n<-n+sumneg

Fin_si

Fin

**Ejercicio d**

* **Declaración de Variables**

p, d(0-n), flag, i(0-1)

* **Inicialización de Variables**

p<-0, flag<-0

* **Entrada de datos**

Inicio

<<"Ingrese el valor de la pendiente"

p

Si(p<0.5)entonces

flag<-0

SiNo

flag<-1

Fin_si

Fin

**Ejercicio e**

* **Declaración de Variables**

edad, i(0-120)

* **Inicialización de Variables**

edad<-0

* **Entrada de datos**

Inicio

<<"Ingrese la edad de la persona"

edad

Si(edad>=18)entonces

<<"La persona es mayor de edad"

SiNo

<<"La persona es menor de edad"

Fin_si

Fin

**Ejercicio f**

* **Declaración de Variables**

sexo, x(1)

* **Inicialización de Variables**

sexo<-0

* **Entrada de datos**

Inicio

<<"Ingrese su sexo (F) si es Mujer y (M) si es Hombre"

sexo

Si(sexo==f)

<<"Es una mujer"

SiNo

<<"Es un hombre"

Fin_si

Fin

**Ejercicio g**

* **Declaración de Variables**

voltio1, voltio2, a, b, aprox, d(0-n)

* **Inicialización de Variables**

voltio1<-0, voltio2<-0, a<-0.001, b<-0, aprox<-0

* **Entrada de datos**

Inicio

<<"Ingrese el voltio 1"

voltio1

<<"Ingrese el voltio 2"

voltio2

b<-voltio1-voltio2

Si(b<a)entonces

aprox<-0

SiNo

aprox<-((voltio1-voltio2)/2)

Fin_si

Fin

**Ejercicio h**

* **Declaración de Variables**

f, i(0-n)

* **Inicialización de Variables**

f<-0

* **Entrada de datos**

Inicio

<<"Ingrese la frecuencia"

f

Si(f>60)entonces

"La frecuncia es demasiado alta"

Fin_si

Fin

**Ejercicio i**

* **Declaración de Variables**

temp1, temp2, error, a, d(0-n)

* **Inicialización de Variables**

temp1<-0, temp<-0, error<-0, a<-0

* **Entrada de datos**

Inicio

<<"Ingrese la temperatura 1"

temp1

<<"INgrese la temperatura 2"

temp2

a<-(temp1-temp2)

Si(a>2.4)entonces

error<-((temp1-temp2)*0.01)

Fin_si

Fin

**Ejericio j**

* **Declaración de Variables**

teorico, experimental, error, a, d(0-n)

* **Inicialización de Variables**

teorico<-0, experimental<-0, error<-0, a<-0

* **Entrada de datos**

Inicio

<<"Ingrese teorico"

teorico

<<"Ingrese experimental"

experimental

a<-(teorico-experimental)

Si(a>5)entonces

error<-((teorico-experiemntal)*100)

Fin_si

Fin

**Ejercicio k**

* **Declaración de Variables**

x, y, z, p, i(0-n)

* **Inicialización de Variables**

x<-0, y<-0, z<-0, p<-0

* **Entrada de datos**

Inicio

<<"Ingrese el valor de x"

x

<<"Ingrese el valor de y"

y

<<"Ingrese valor de z"

z

Si(x<y)entonces

Si(z<20)entonces

<<"Ingrese el valor de p"

p

Fin_si

Fin_si

Fin

**Ejercicio l**

* **Declaración de Variables**

d, t, i(0-n)

* **Inicialización de Variables**

d<-0, t<-0

* **Entrada de datos**

Inicio

<<"Ingrese el valor de la distancia"

d

Si(d>20)&&(d<35)entonces

<<"Ingrese el valor de tiempo"

t

Fin_si

***


**Ejercicio 2**

* **Declaración de Variables**

dia, i(1-31), mes, i(1-12), año, i(1990-2010)

* **Inicialización de Variables**

dia<-0, mes<-0, año<-0

* **Entrada de datos**

Inicio

<<"Ingrese el dia"

dia

<<"Ingrese el mes"

mes

<<"Ingrese el año"

año

Si(dia<=31)entonces

Si(mes<=12)entonces

Si(año>=1990)&&(año>=2010)

***


**Ejercicio 3**

* **Declaración de Variables**

a, b, i(0-n)

* **Inicialización de Variables**

a<-0, b<-0

* **Entrada de datos**

Inicio

<<"Ingrese el 1er numero"

a

<<"Ingrese el 2do numero"

b

Si(a MOD b =0)entonces

<<"El numero "+a, "si es divisible para: "+b

SiNo

<<"El numero "+a, "no es divisible para: "+b

Fin_si

Fin

***


**Ejercicio 4**

* **Declaración de Variables**

t, i(1-60) p, d(0-n)

* **Inicialización de Variables**

t<-0, p<-0

* **Entrada de datos**

Inicio

<<"Ingrese el tiempo"

t

Si(t<=35)entonces

p<- 0.46*t

<<"La presion es: "+p

SiNo

p<- (0.19*t)+(9.45)

<<"La presion es: "+p

Fin_si

Fin

***


**Ejercicio 5**

* **Declaración de Variables**

a, b, c, d, d(0-n)

* **Inicialización de Variables**

a<-0, b<-0, c<-0, d<-0

* **Entrada de datos**

Inicio

<<"INgrese el valor de a"

a

<<"INgrese el valor de b"

b

<<"Ingrese el valor de c"

c

d<- raiz((a^2)+(b^2))

Si(c=d)entonces

<<"Si pueden ser las medidas de los lados de un triangulo rectangulo"

SiNo

<<"No pueden ser las medidas de los lados de un triangulo rectangulo"

Fin_si

Fin

***


**Ejercicio 7**

* **Declaración de Variables**

a, b, i(0-n)

* **Inicialización de Variables**

a<-0, b<-0

* **Entrada de datos**

Inicio

<<"Ingrese el numero a"

a

<<"Ingrese el numero b"

b

Si(a>b)entonces

<<"El primer numero es mayor"

SiNo

<<"El primer numero es menor"

Fin_si

Fin


***


**Ejercicio 10**

* **Declaración de Variables**

a, b, c, i(0-n)

* **Inicialización de Variables**

a<-0, b<-0, c<-0

* **Entrada de datos**

Inicio

<<"Ingrese el valor de a"

a

<<"Ingrese el valor de b"

b

<<"Ingrese el valor de c"
c

Si(b>a)entonces

Si(c>b)etonces

<<"Los numeros estan en orden"

SiNo

<<"Los numeros estan en desorden"

Fin_si

SiNo

<<"Los numeros estan en desorden"

Fin_si

Fin


***

**Ejercicio 11**

* **Declaración de Variables**

x, i(0-n)

* **Inicialización de Variables**

x<-0

* **Entrada de datos**

Inicio

<<"Ingrese el numero"

x

Si(x<0)entonces

<<"El numero "+x, "es menor que cero"

SiNo

<<"El numero "+x, "es mayor que cero"

Fin_si

Fin


***

**Ejercicio 14**

* **Declaración de Variables**

n, i(0-n)

* **Inicialización de Variables**

n<-0

* **Entrada de datos**

Inicio

<<"Ingrese el numero"

n

Si(n>=30)o(n<0)

<<"El numero "+n, "es mayor a 30 o negativo"

SiNo

Si() Fin


***


**Ejercicio 17**

* **Declaración de Variables**

alum, precio i(1-n)

* **Inicialización de Variables**

alum<-0, precio<-0

* **Entrada de datos**

Inicio

<<"Ingrese la cantidad de alumnos"

alum

Si(alum>250)

precio<-alum*5000

<<"El precio seria de: "+precio

SiNo

precio<-(10000+(alum*5000))

<<"El precio seria de: "+precio

Fin_si

Fin

***


**Ejercicio 18**

* **Declaración de Variables**

a, b, c, i(0-n)

* **Inicialización de Variables**

a<-0, b<-0, c<-0

* **Entrada de datos**

Inicio


<<"Ingrese el valor del 1er numero"

a

<<"Ingrese el valor del 2do numero"

b

<<"Ingrese el valor del 3er numero"

c

Fin

