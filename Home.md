### Creación de la función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función.

```scala
   def func_integracion(a:Int, b:Int, f:(Double) => Double):Double = {(b-a)*(f(a)+ (4*f((a+b)/2.0))+ f(b))/6}
```

### Aproxima el valor de las siguientes integrales definidas usando la función integracion
```scala
   val funcion1: (Double)=> Double =(x:Double) => -math.pow(x,2)+(8*x)-12
   val funcion2: (Double)=> Double=(x:Double) => 3*math.pow(x,2)
   val funcion3: (Double)=> Double=(x:Double) => x + (2*math.pow(x,2))-math.pow(x,3)+ (5*math.pow(x,4))
   val funcion4: (Double)=> Double=(x:Double) => ((2*x)+1)/(math.pow(x,2)+x)
   val funcion5: (Double)=> Double=(x:Double) => math.exp(x)
   val funcion6: (Double)=> Double=(x:Double) => 1 / math.sqrt(x-1)
   val funcion7: (Double)=> Double=(x:Double) => 1/ (1+math.pow(x,2))
   // Uso de la funcion integracion como parametro
   val x1= func_integracion(3,5,funcion1)
   val x2=func_integracion(0,2,funcion2)
   val x3= func_integracion(-1,1,funcion3)
   val x4= func_integracion(1,2,funcion4)
   val x5=func_integracion(0,1,funcion5)
   val x6=func_integracion(2,3,funcion6)
   val x7=func_integracion(0,1,funcion7)
   ```
### Calcula el error que se presenta en cada aproximación
 ```scala
def error(ve:Double,x: Double)= math.abs(ve -x)

error(7.33,x1)
error(8.0,x2)
error(3.333,x3)
error(1.09861,x4)
error(1.71828,x5)
error(0.828427,x6)
error(0.785398,x7)
 ```
# TABLA DE VALORES DE LAS VARIACIONES DEL MÉTODO DE SIMPSON. 
| F(X)  |  Valor Simpson 1/3|  Valor Esperado  | error| 
| ------------- | ------------- | ------------- | ------------- | 
|![](https://latex.codecogs.com/svg.image?I%20=%20\int_{3}^{5}%20(-x^{2}+8x-12)%20dx)|7.3333333333 | 7,33 |0.0033333333333329662| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{0}^{2}%20(3x^{2})%20dx) |8.0   | 8 |0.0| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{-1}^{1}%20(x+2x^{2}-x^{3}+5x^{4})%20dx) |4.666666666667  | 3,333 |1.3336666666666668| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{1}^{2}%20(\frac{2x+1}{x^{2}+x})%20dx)  |1.099999999999 | 1,09861 |0.0013899999999997803| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{0}^{1}%20\epsilon%20^{x}%20dx) |1.71886115187659  | 1,71828 |5.811518765928003E-4| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{2}^{3}%20(\frac{1}{\sqrt{x-1}})%20dx)|0.82884888508162422   | 0,828427 |4.2185081624213083E-4| 
| ![](https://latex.codecogs.com/svg.image?I%20=%20\int_{0}^{1}%20\frac{1}{1+x^{2}}%20dx)  |0.783333333333   | 0,785398|0.0020646666666667146| 