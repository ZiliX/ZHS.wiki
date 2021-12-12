**Código:**

`#include<iostream>`

`using namespace std;`

`int main(){`
    `int Life = 30, Attack = 10, Goldcoins = 10, LifeLimit = 30, Dodge = 3;`
    `int a = 0, b = 0, c = 0, d = 0;`
    `cout << "On the 18th birthday of the princess, a grand birthday banquet was held, but it also disturbed the Devil. When the princess made a wish to blow the candles, an angry Devil appeared, disrupted the banquet and took the princess away, everyone was terrified. The old king promised that whoever can defeat the Devil and bring the princess back, he will marry the princess to him and bestowed the title of the bravest knight." << endl;`
    `cout << "This is a game to save the princess, defeat the Devil, rescue the princess, and become the bravest knight. Good luck everyone!" << endl;`
    
    `for(int i=0; i<1; i--){`
        `cout << endl << "1. Purchase equipment and restore life." << endl;`
        `cout << "2. Fighting monsters area." << endl;`
        `cout << "3. Personal information." << endl;`
        `cout << "4. Exit the game." << endl << "Enter: ";`
         `cin >> a;`
    `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`On the 18th birthday of the princess, a grand birthday banquet was held, but it also disturbed the Devil. When the princess made a wish to blow the candles, an angry Devil appeared, disrupted the banquet and took the princess away, everyone was terrified. The old king promised that whoever can defeat the Devil and bring the princess back, he will marry the princess to him and bestowed the title of the bravest knight.`_

_`This is a game to save the princess, defeat the Devil, rescue the princess, and become the bravest knight. Good luck everyone!`_

_`1. Purchase equipment and restore life.`_
_`2. Fighting monsters area.`_
_`3. Personal information.`_
_`4. Exit the game.`_
_`Enter: `_

**Explicação:**

- As linhas que começam pelo carácter cardinal (#) são directivas de pré-compilação. Estas não são linhas de código executável mas apenas indicações para o compilador. Neste caso #include <iostream> indica ao pré–processador do compilador que inclua os cabeçalhos existentes no ficheiro iostream relativos a funções utilizadas na entrada e saída de dados de um programa.
- using namespace std serve para definir um "espaço de nomes", ou namespace, evita duplicidade com, por exemplo, outras implementações com nomes semelhantes.
- A função main é o ponto por onde todos os programas em C++ começam a sua execução. main é seguido de parêntesis (( )) porque é uma função. O conteúdo da função main que está imediatamente a seguir à declaração formal, está contido entre chavetas ({ }).
- int é uma definição de uma variável que pode guardar valores do tipo int (inteiros). Por exemplo, int Life = 30 é a definição de uma variável "Life" do tipo int com valor inicial 30.
- cout (console output) é um objecto normalmente associado ecrã. cout está declarado no ficheiro de cabeçalhos (header file) iostream, portanto para poder usar o cout é necessário incluir o ficheiro iostream. Note–se que esta frase termina com ponto vírgula (;). Este carácter significa o fim da instrução e tem obrigatoriamente que ser incluído depois de qualquer instrução.
- endl é um manipulador de stream que faz “pular a linha”, ou seja, quebra da linha.