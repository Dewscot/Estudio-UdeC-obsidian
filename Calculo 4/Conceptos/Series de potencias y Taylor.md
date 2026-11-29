# Series de potencias y Taylor

> Cálculo IV — Certamen 2. Repaso del bloque estudiado el 28 de noviembre de 2026. Referencia principal: apuntes del profesor *Series, expansión en serie de Taylor* y Listado 8. Las observaciones sobre errores y estrategias provienen de nuestra práctica.

## 1. Series complejas y series de potencias

Una serie $\sum z_n$ converge si sus sumas parciales convergen en $\mathbb C$. Equivalentemente, convergen las series de partes reales e imaginarias.

Condición necesaria: si $\sum u_n$ converge, entonces $u_n\to0$. La recíproca es falsa (serie armónica).

Una serie de potencias tiene la forma

$$
\sum_{n=0}^{\infty}a_n(z-z_0)^n.
$$

- $z_0$: centro; $a_n$: coeficiente n-ésimo; $(z-z_0)^n$: potencia de orden $n$; $a_n(z-z_0)^n$: término general; $n$: índice.
- El módulo $|z-z_0|$ mide la distancia al centro.
- Disco abierto: $D(z_0,R)=\{z\in\mathbb C:|z-z_0|<R\}$.
- El centro determina la ubicación y los coeficientes determinan el radio de una serie dada en forma estándar. Al cambiar el centro de la expansión de una función, también pueden cambiar los coeficientes y el radio.

### Serie geométrica

$$
\sum_{n=0}^{\infty}Aq^n=\frac{A}{1-q},\qquad |q|<1.
$$

$A$ y $q$ pueden depender de $z$, pero no de $n$. Una sucesión no nula de términos es geométrica si su cociente consecutivo es constante respecto de $n$. No basta con que aparezca $z^n$, ni se exige que los coeficientes sean independientes de $n$.

Ejemplo: $\sum 3^nz^n=1/(1-3z)$ para $|z|<1/3$. En cambio, $\sum z^n/n!$ no es geométrica como serie en $z$.

## 2. Radio de convergencia

Para $0<R<\infty$:
- $|z-z_0|<R$: convergencia absoluta.
- $|z-z_0|>R$: divergencia.
- $|z-z_0|=R$: estudiar cada caso por separado. No generalizar el comportamiento de la geométrica.

Si $R=0$, solo converge en el centro; si $R=\infty$, converge absolutamente en todo $\mathbb C$.

### Criterios para una serie de potencias estándar

Cociente (si los coeficientes son no nulos a partir de cierto índice y existe el límite):

$$R=\lim_{n\to\infty}\left|\frac{a_n}{a_{n+1}}\right|.$$

Raíz (Cauchy-Hadamard):

$$\frac1R=\limsup_{n\to\infty}\sqrt[n]{|a_n|}.$$

Si existe el límite ordinario, sustituye al limsup. Si el límite superior es cero, $R=\infty$; si es infinito, $R=0$.

El cociente suele simplificar factoriales; la raíz suele simplificar potencias exponenciales. Identificar bien los coeficientes antes de aplicar las fórmulas.

### Si aparecen exponentes como $2n$ o $3n$

No aplicar directamente la fórmula del radio a los coeficientes de $(z-z_0)^{kn}$ como si fueran los de $(z-z_0)^n$.

Es preferible aplicar el criterio de la raíz al término completo $u_n$:

$$L=\limsup_{n\to\infty}\sqrt[n]{|u_n|}.$$

Si $L<1$, convergencia absoluta; si $L>1$, divergencia; si $L=1$, el criterio no decide.

Ejemplo: $u_n=3^n(z-i)^{3n}$, entonces $L=3|z-i|^3$ y

$$3|z-i|^3<1\iff |z-i|<\frac1{\sqrt[3]{3}}.$$

El disco es $D(i,1/\sqrt[3]{3})$. También se puede reconocer una geométrica con razón $3(z-i)^3$.

## 3. Holomorfía, derivación e integración

**Definición:** $f$ es holomorfa en un abierto $D$ si es complejamente derivable en cada punto de $D$. Es entera si $D=\mathbb C$.

Polinomios, exponencial, seno y coseno son enteros. Sumas, productos, composiciones y cocientes conservan la holomorfía donde están definidos; para cocientes, el denominador debe ser no nulo.

**Teorema de las series de potencias:** una serie con radio $R>0$ define una función holomorfa en $D(z_0,R)$. Dentro de ese disco se puede derivar e integrar término a término, conservando el radio de convergencia:

$$f'(z)=\sum_{n=1}^{\infty}na_n(z-z_0)^{n-1},$$

$$F(z)=C+\sum_{n=0}^{\infty}\frac{a_n}{n+1}(z-z_0)^{n+1},\qquad F'=f.$$

No aumentar el índice inicial mecánicamente: primero comprobar si el término inicial desaparece al derivar. Por ejemplo, la serie del seno comienza con $z$, por lo que su derivada conserva el índice inicial cero si se usa la notación con potencias $2n+1$.

### Evaluación en el centro

Igualar el exponente a cero, comprobar que el índice obtenido está dentro del rango de la sumatoria y evaluar únicamente ese coeficiente. Las potencias positivas se anulan. Si no hay término constante, el resultado es cero. Esto es para series de potencias, no para expresiones con potencias negativas.

En particular,

$$f(z_0)=a_0,\quad f'(z_0)=a_1,\quad f''(z_0)=2!a_2,\quad f^{(n)}(z_0)=n!a_n.$$

## 4. Teorema de Taylor

Sea $f$ holomorfa en un abierto $D\subseteq\mathbb C$, $z_0\in D$ y $R>0$ tal que $D(z_0,R)\subseteq D$. Entonces

$$f(z)=\sum_{n=0}^{\infty}\frac{f^{(n)}(z_0)}{n!}(z-z_0)^n,\qquad z\in D(z_0,R).$$

La serie converge y **coincide con la función** en ese disco. Su radio de convergencia es al menos $R$, no necesariamente exactamente $R$ para cualquier disco elegido.

Distinguir las dos direcciones:
- Dada una serie: radio positivo implica holomorfía de la función que define dentro del disco.
- Dada una función: holomorfía en un disco garantiza que coincide allí con su Taylor.

En complejo, ser derivable en todos los puntos de un abierto implica tener derivadas de todos los órdenes y ser localmente representable por Taylor. Ser derivable en un punto aislado no basta. En real, incluso ser infinitamente diferenciable no garantiza coincidir con Taylor. Las derivadas de una función holomorfa pueden ser cero.

### Construcción y cambio de centro

1. Identificar dominio de holomorfía y centro.
2. Elegir derivadas sucesivas o adaptación de una serie conocida.
3. Escribir la serie en potencias de $z-z_0$ y determinar su región de validez.
4. Comprobar el término constante: $a_0=f(z_0)$.

Truco: $z=(z-z_0)+z_0$. Es una igualdad algebraica: cambia la representación, no la función.

Ejemplo trabajado:

$$\frac1{z-1}=-\sum_{n=0}^{\infty}z^n,\qquad |z|<1.$$

En $z_0=-1$:

$$\frac1{z-1}=\frac1{(z+1)-2}=-\frac12\frac1{1-(z+1)/2}=-\sum_{n=0}^{\infty}\frac{(z+1)^n}{2^{n+1}},\qquad |z+1|<2.$$

Misma función, distintas expansiones. Para esta función racional, el radio es la distancia al polo $z=1$. En general, el mayor disco contenido en un dominio de holomorfía garantiza la igualdad allí; una serie puede prolongarse más allá de un corte de rama elegido, por lo que no se debe identificar automáticamente la distancia al corte con el radio exacto de convergencia.

## 5. Expansiones fundamentales (centro cero)

| Función | Serie | Radio |
|---|---|---|
| $1/(1-z)$ | $\sum_{n=0}^\infty z^n$ | $1$ |
| $e^z$ | $\sum_{n=0}^\infty z^n/n!$ | $\infty$ |
| $\sin z$ | $\sum_{n=0}^\infty (-1)^nz^{2n+1}/(2n+1)!$ | $\infty$ |
| $\cos z$ | $\sum_{n=0}^\infty (-1)^nz^{2n}/(2n)!$ | $\infty$ |
| $\operatorname{Log}(1+z)$ | $\sum_{n=1}^\infty (-1)^{n-1}z^n/n$ | $1$ |
| $\operatorname{Log}(1-z)$ | $-\sum_{n=1}^\infty z^n/n$ | $1$ |

La igualdad está garantizada dentro del disco indicado. No se está clasificando aquí la convergencia sobre su frontera.

- Seno: $z-z^3/3!+z^5/5!-\cdots$. Potencias impares.
- Coseno: $1-z^2/2!+z^4/4!-\cdots$. Potencias pares.
- Rama principal: $\operatorname{Log}(z)$ es holomorfa en $\mathbb C\setminus(-\infty,0]$.
- $\operatorname{Log}(1+z)$ excluye $(-\infty,-1]$; $\operatorname{Log}(1-z)$ excluye $[1,\infty)$.

### Recuperación de las expansiones

- Exponencial: todas sus derivadas en cero valen uno.
- Seno: ciclo de derivadas seno, coseno, menos seno, menos coseno. En cero: $0,1,0,-1$.
- Coseno: derivar la serie del seno y cancelar $(2n+1)$ con el factorial.
- Logaritmo: derivar $\operatorname{Log}(1+z)$, expandir $1/(1+z)$ como geométrica, integrar término a término y usar $\operatorname{Log}(1)=0$ para hallar la constante.
- Para $\operatorname{Log}(1-z)$, sustituir $z\mapsto -z$ en la expansión anterior: $(-1)^{n-1}(-1)^n=(-1)^{2n-1}=-1$.

### Puente a singularidades y Laurent

$$\frac{\sin z}{z}=\sum_{n=0}^\infty\frac{(-1)^nz^{2n}}{(2n+1)!}=1-\frac{z^2}{3!}+\frac{z^4}{5!}-\cdots,\qquad z\ne0.$$

La serie converge en todo $\mathbb C$, pero el cociente original no está definido en cero. Asignar el valor 1 en cero produce una extensión entera. Este será un ejemplo de singularidad removible. No confundir esta serie con la del coseno.

## 6. Errores personales y trucos de comprobación

| Error observado | Corrección o comprobación |
|---|---|
| Confundir $n+1$ con $1/(n+1)$ | Identificar lo que multiplica la potencia completa. |
| Invertir el cociente al calcular $R$ | Escribir primero $a_n$ y $a_{n+1}$; comprobar la fórmula antes de simplificar. |
| Confundir signo del centro | Si $z_0=-1$, debe aparecer $z+1$ y el disco se escribe $D(-1,R)$. |
| Tomar el radio de una variable auxiliar como radio de $z$ | Volver a una desigualdad de la forma $|z-z_0|<R$. |
| Obtener 1 como límite de $n+1$ | Escribir explícitamente $\lim_{n\to\infty}(n+1)=\infty$. |
| Expandir factoriales innecesariamente | $(n+2)!=(n+2)(n+1)!$; desarrollar el mayor hasta cancelar el menor. |
| Usar geométrica solo porque aparece $z^n$ | Comprobar si la razón es independiente de $n$. |
| Aumentar siempre el índice al derivar | Ver si el término inicial era constante y se anula. |
| Suponer que todo desaparece al evaluar en el centro | Igualar el exponente a cero y verificar el rango del índice. |
| Sustituir $n=2$ cuando se encontró $n=3$ | Escribir el valor del índice antes de reemplazar en todo el coeficiente. |
| Cambiar la función al cambiar el centro | Usar $z=(z-z_0)+z_0$ y comprobar el denominador. |
| Omitir puntos suspensivos al escribir una expansión | Usar $\cdots$ o indicar que se trata de una truncación. |
| Confundir seno y coseno al dividir por $z$ | Revisar los factoriales, no solo las potencias. |
| Confundir el dominio de la función con el disco de la serie | Escribir por separado dominio, región de igualdad y radio de convergencia. |

## 7. Recuperación activa antes de Laurent

Sin mirar la solución, reconstruir: la expansión de $1/(z-1)$ en $z_0=-1$; la expansión de $\operatorname{Log}(1-z)$ a partir de la geométrica; y los primeros tres términos de $\sin(z)/z$, especificando dominio y región de igualdad. Si el tiempo es escaso, priorizar recordar las cinco expansiones fundamentales y cómo extraer un término concreto de una sumatoria.

Después, continuar con series de Laurent: potencias negativas, anillos de convergencia y clasificación de singularidades. Referencia del profesor: Listado 9, ejercicios 1–3.

## 8. Tarjetas Anki Bridge

¿Qué distingue el dominio de una función del disco de convergencia de su serie de Taylor? ⇢%%oab:basic:v1%%El dominio indica dónde está definida la función; el disco indica dónde converge la serie en su interior. La igualdad con la función se justifica mediante Taylor o una identidad válida allí. No necesariamente coinciden.

¿Cómo reconocer una serie geométrica aunque sus coeficientes dependan de n? ⇢%%oab:basic:v1%%Reescribir el término como $Aq^n$, con $A$ y $q$ independientes de $n$. Su suma es $A/(1-q)$ para $|q|<1$.

¿Cómo se calcula el radio de una serie de potencias estándar y cuándo no conviene usar directamente el coeficiente visible? ⇢%%oab:basic:v1%%$R=\lim |a_n/a_{n+1}|$ si existe y es aplicable, o $1/R=\limsup\sqrt[n]{|a_n|}$. Si aparecen potencias $kn$ en vez de $n$, aplicar el criterio al término completo o adaptar la variable y volver a $z$.

¿Qué ocurre dentro, fuera y sobre la frontera del disco de convergencia? ⇢%%oab:basic:v1%%Dentro hay convergencia absoluta, fuera divergencia, y en la frontera se analiza por separado. Si $R=0$ solo converge en el centro; si $R=\infty$ converge en todo el plano.

¿Cuándo se elimina el primer término al derivar una serie y cómo se evalúa la derivada en el centro? ⇢%%oab:basic:v1%%Se elimina si es constante (o su derivada es cero); no cambiar el índice mecánicamente. Al evaluar en el centro, buscar el exponente cero, comprobar el rango del índice y evaluar el coeficiente que sobrevive.

¿Qué hipótesis exige el teorema de Taylor complejo y qué garantiza? ⇢%%oab:basic:v1%%$f$ holomorfa en un abierto $D$, $z_0\in D$ y $D(z_0,R)\subseteq D$ con $R>0$. Garantiza $f(z)=\sum_{n=0}^\infty f^{(n)}(z_0)(z-z_0)^n/n!$ en ese disco.

¿Qué diferencia hay entre la diferenciabilidad infinita real y la holomorfía compleja respecto de Taylor? ⇢%%oab:basic:v1%%La holomorfía en un abierto implica derivadas de todos los órdenes y coincidencia local con Taylor; la diferenciabilidad infinita real por sí sola no garantiza esa coincidencia.

¿Cómo introducir un nuevo centro sin modificar la función original y qué comprobación rápida hacer? ⇢%%oab:basic:v1%%Usar $z=(z-z_0)+z_0$, reorganizar y comprobar que las potencias son de $z-z_0$ y que el término constante es $f(z_0)$.

¿Cómo reconstruir las series del seno y coseno y cuál es su radio? ⇢%%oab:basic:v1%%Seno: ciclo de derivadas en cero $0,1,0,-1$, serie $z-z^3/3!+z^5/5!-\cdots$. Coseno: derivar seno, obteniendo $1-z^2/2!+z^4/4!-\cdots$. Ambas tienen $R=\infty$ porque son enteras.

¿Cómo obtener la expansión de $\operatorname{Log}(1-z)$ y dónde vale? ⇢%%oab:basic:v1%%Expandir su derivada $-1/(1-z)$ geométricamente, integrar término a término y usar $\operatorname{Log}(1)=0$. Resulta $-\sum_{n=1}^\infty z^n/n$ para $|z|<1$; el dominio de la rama principal compuesta es $\mathbb C\setminus[1,\infty)$.
