# alt-f4 wiki

### Descripción
Nuestro grupo, Alt-f4, ha creado un trabajo del estilo _escape room_ con temática de espías. La misión principal es conseguir reinstaurar la peseta como moneda moneda oficial. No todos los objetivos iniciales se han podido plasmar en el objetivo final, por ejemplo al principio teníamos pensado añadir un cronómetro, pero debido a la complejidad que suponía tuvimos que desechar la idea.

El logo del trabajo es:

![](https://github.com/aigora/twQ103_2122-alt-f4/blob/master/logo.png)

Tuvimos que implementar una función:
-Una para leer, comparar respuestas y sumar o restar puntos. A parte solo deja elegir opción a los jugadores que todavía tengan puntos.


El programa es fácil de entender, funciona de esta forma:
- Hay una struct que define a los jugadores (nombre, opción y puntos).
- Una función void que sirve para comparar cada respuesta con la respuesta correcta y suma o resta puntos.
* El propio int main:
    * Mediante la opción pedida en pantalla el programa se mete en uno de los 3 _case_.
        * Case 1: sirve para empezar una partida nueva. Pide el numero de jugadores, los nombres y la dificultad. Se exponen las preguntas.
        * Case 2: sirve para poder cargar una partida ya empezada.
        * Case 3: muestra la temática del juego y los créditos por pantalla.

La función más importante del programa es la que compara respuestas, en nuestro caso la llamamos **preguntas** y es una función tipo void. El código es el siguiente:
```
void preguntas(int R_Correcta, int njug,struct TJugadores jugadores[]){
int i;


for(i=0;i<njug;i++){
    if(jugadores[i].monedas>0){
    fflush(stdin);
    printf("Respuesta del jugador %d:\n",i+1);
    scanf("%d",&jugadores[i].opcion);
    }else if(jugadores[i].monedas<=0){
    jugadores[i].monedas=0;
    printf("\nEl agente %s ha caido en combate\n",jugadores[i].nombre);
    }
}
for(i=0;i<njug;i++){
    if(jugadores[i].opcion==R_Correcta){
        jugadores[i].monedas++;
    }else{
    jugadores[i].monedas--;
    }
}
printf("\n La respuesta correcta es %d)\n",R_Correcta);
for(i=0;i<njug;i++){
    printf("\nPesetas del agente %s:%d\n",jugadores[i].nombre,jugadores[i].monedas);
}
return;
}
```
Para pedir en el main la funcion utilizamos:
`preguntas(2,njug,jugadores)` siendo 2 por ejemplo la opción correcta, njug el número de jugadores y jugadores el vector de estructuras.
Nos dimos cuenta que para pregunta tenía que haber una respuesta y que el número de puntos tendría que ir variando. Por eso la función tiene como parámetros el numero de jugadores, la respuesta correcta y la estructura de jugadores. Esta función devuelve el nombre de cada agente con sus puntos.

En un fichero llamado _marcador_ se van guardando los jugadores con las puntuaciones. Esto sirve para a la hora de cargar partida retornar esa información, en caso de empezar una partida nueva se borra la información del documento y se escribe la de la partida que se esté jugando.
