# Modelo robot (three js)
- Mover modelo del Pol
- Interfaz para que el usuario pueda ver qué eje es cual
- Zonas de peligro del brazo

# Snap
## Bloques
### Animación de rotación
Si hacemos que el bloque de rotar un eje X grados haga un emit, el brazo hará esto:  
![Imgur](https://imgur.com/KMWFnDU.png)

Por eso hay que hacer que los bloques de mover ejes hagan una "animación", que sería sumar 0.01 grados desde los grados actuales hasta llegar a los grados, por ejemplo, para ir de 0 a 1, sumar 0.1 a 0 y enviar un emit, sumar a 0.1 (grados actuales) 0.1 y enviar emit... Para obtener algo así:  
![Imgur](https://imgur.com/x0xaBZc.png)

### Funcionamiento
Para facilitar la faena los bloques de JavaScript no tendrán código (es un rollo editarlo), sino que llamarán a funciones (por window.moverEje() o algo así)

**Ejemplo de bloque con código:**  
![Imgur](https://imgur.com/RUQYhiP.png)

**Ejemplo de bloque sin código:**  
![Imgur](https://imgur.com/nQ0U8I5.png)

### Pasar variables a bloques
Investigar cómo pasar variables del bloque al bloque de JavaScript.

### Ideas de bloques simples
- Etiqueta que represente cada eje
- Posicionar ejes
- Colocar ejes en rotacion default
- Rotar eje X, Y grados 

### Ideas de bloques complejos
- Animaciones o algo

### Control de errores
Comprobar que solo pasen números a los bloques. (ampliar una vez estén definidos los bloques).

## Cargar automáticamente nuestros bloques
Para cargar bloques custom, hay que importarlos:  
![Imgur](https://imgur.com/Lwd1Fw8.png)

Hay que ver cómo automatizarlo. 


## Activar automáticamente JavaScript en la web  
![Imgur](https://imgur.com/wwT2M7r.png)

## Mover robot local o remoto
Como la página da la opción de mover un robot remoto o uno local, el código
de las etiquetas tiene que poder diferenciar qué es lo que quiere hacer el 
usuario y mover el robot local (tocando por javascript las variables del modelo) o remoto (haciendo emits).

## Integrar robot

## Eliminar bloques que no se usaran
Por ejemplo:  
![Imgur](https://imgur.com/LfHXv7W.png)


# socket.io
## Servidor
nada (creo?)
## Cliente
- Funciones para conectarse y desconectarse del servidor.
- Funciones que hagan emits para mover ejes

# Página para subir bloques
//TODO
