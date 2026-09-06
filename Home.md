![alt](url)Bem-vindo ao wiki liiimax!
.meu-coracao {
    position: absolute;
    top: junto-de-voce;
    display: flex;
    love: infinite;
}<html>
<body>
<!--StartFragment-->
23456789101112131415161718192021222324252627282930313233343536373839404142434445464748495051 | //================================================================// Descricao: O programa calcula e mostra o enésimo termo//            da sequência Fibonacci sem uso de recursividade.//================================================================ // Bibliotecas#include <stdio.h>#include <stdlib.h> // Protótipo da função fibonacciint fibonacci(int n); // Função Principalint main(int argc, char** argv) {    int n;     // Lê a posição do termo    printf("Digite a posicao: ");    scanf("%d", &n);     // Imprime o termo    printf("O termo: %d\n", fibonacci(n));     system("pause");    return 0;} // Função Fibonacciint fibonacci(int n) {    int anterior = 0,        proximo = 1,        aux,        i;     // Se for o primeiro número da lista    if(n == 1) {        return 0;    // Se for o segundo número da lista    } else if(n == 2) {        return 1;    // Se for um número a partir da terceira posição    } else {        // Calcula os valores dois a dois até chegar na posição requerida        for(i = 3; i <= n; i++) {            aux = proximo;            proximo = anterior + proximo;            anterior = aux;        }        return proximo;    }}
-- | --


<!--EndFragment-->
</body>
</html>