## Manejo de posición y rotación:

Para rotar el suelo se hace una simple asignación de rotación usando la función de Quaternion.Euler, esto convierte nuestro angulo definido al quaternion que se requiere para asignarlo a piso.transform.rotation.

![image](https://user-images.githubusercontent.com/81935360/119277294-ae32f200-bbd3-11eb-937c-06c104c370d5.png)

Para rotar el cubo (este sera el objeto que se deslizara) de acuerdo a la rotación del suelo, lo que se hace es igualar su vector local que apunta hacia "arriba" con el del suelo. 

![image](https://user-images.githubusercontent.com/81935360/119277306-bd19a480-bbd3-11eb-8f74-929bbef50b3b.png)

Debido a que el cubo siempre se moverá de forma paralela al suelo, podemos simplificar el problema si basamos la posición del objeto de acuerdo a el sistema de coordenadas local del suelo, de esta forma el único componente del cubo que se cambiara sera el de x, por lo que no tenemos que dividir nuestra aceleración entre x y y.

## Definición de variables:

Lo primero que definimos en nuestro problema serán las fuerzas necesarias para hacer el calculo, la primera de estas siendo la fuerza de fricción, se calcula de la siguiente forma:

![image](https://user-images.githubusercontent.com/81935360/119277329-d0c50b00-bbd3-11eb-8768-ccb4d7fbd503.png)

La multiplicación de el coeficiente de fricción y el signo del angulo se realiza para que el cubo pueda deslizarse de forma correcta sin importar hacia que dirección se rote el suelo.

Para calcular la aceleración se utiliza la fuerza de fricción y la otra componente de la fuerza de gravedad, esto se divide entre la masa. 

![image](https://user-images.githubusercontent.com/81935360/119277336-e0dcea80-bbd3-11eb-9662-e35541929f62.png)

El primer if se realiza para el caso en el que la fuerza de fricción sea mayor que la fuerza que desliza el objeto, el if interior a este se realiza para que, si existe un cambio en el angulo mientras el cubo ya se este moviendo, este pueda frenar de una forma realista.

Después de calcular la aceleración esta simplemente se aplica a la velocidad y posteriormente a la posición.  

![image](https://user-images.githubusercontent.com/81935360/119277949-47afd300-bbd7-11eb-917b-f5ad7cb49193.png)

## Créditos de imagen de fondo:
URL: https://ansimuz.itch.io/mountain-dusk-parallax-background

Autor: Ansimuz

 

