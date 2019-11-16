```javascript
function cipher(frase: string){
   var alfabeto = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O',
                   'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'];
   var cifrado = ['E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S',
                  'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D' ];

  var resultado = '';
  var aux = 1;

  for(var i = 0; i< frase.length; i++){
     var letra = frase.substring(i, aux);
     
    if(letra == ''){
       resultado += ' ';
    }else{
       var pos = alfabeto.indexOf(letra);
       resultado += cifrado[pos];
    }
    fim++;
  }
  console.log('Valor criptografado: ', resultado);
}
