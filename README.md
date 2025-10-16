# Token-Ring-MPI
Um programa concorrente em C/MPI que implementa um Token Ring de processos, 
dispostos logicamente na forma de uma fila circular. O primeiro processo (0),
deverá gerar um token = 0, passar este para o próximo processo (1) e aguardar
o recebimento do token do último processo (n-1). O processo inicial, ao receber
de volta o token, vindo do último processo, imprime na tela o valor recebido
e finaliza.
