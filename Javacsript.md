# Creación de un contador

Basado en la función [setInterval](https://www.w3schools.com/jsref/met_win_setinterval.asp)


    <h2>Contador: <span id="contadorSpan"></span></h2>
    
    <script>
    	//Valor inicial
    	var n = 3;
    	//Elemento del DOM donde pondremos el nº
    	var contadorDOM = document.getElementById('contadorSpan');
    	
    	//Ponemos la cifra inicial
    	contadorDOM.innerHTML = n;
    	
    	//Contador de ciclos, identificado en una variable para poder detenerlo
    	var counter = setInterval(restarUno,1000);
    	//Función que va restando y se para al llegar a 0
    	function restarUno() {
    		if(n>0){
    			n--; //Esto equivale a n = n - 1;
    			contadorDOM.innerHTML = n;
    		}
    		else{
    			//Si ha llegado a 0 detenemos el ciclo y avisamos
    			clearInterval(counter);
    			console.log('Ha terminado el contador');
    		}
    		
    	}
    
    </script>

# Pausar el juego

En Javascript podemos lanzar una acción al transcurrir un tiempo determinado en milisegundos mediante la función

	setTimeout(function() {
		//Ejecutamos una acción al pasar un segundo y medio
		
	},1500);
