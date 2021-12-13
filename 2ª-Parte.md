**Código:**

`else if(a == 2){`
  `while(1){`
    `cout << "1. Low-level Monster —— Life 20, Attack 10, Gold coins 50" << endl;`
    `cout << "2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100" << endl;`
    `cout << "3. Advanced Monster —— Life 400, Attack 100, Gold coins 200" << endl;`
    `cout << "4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" << endl;`
    `cout << "5. Devil —— Life 5000, Attack 1000, Gold coins 1000, and pass the game!" << endl;`
    `cout << "0. Exit." << endl << "Enter: ";`
     `cin >> b;`
  `}`
`}`

**Resultado:**

_`1. Low-level Monster —— Life 20, Attack 10, Gold coins 50`_
_`2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100`_
_`3. Advanced Monster —— Life 400, Attack 100, Gold coins 200`_
_`4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500`_
_`5. Devil —— Life 5000, Attack 1000, Gold coins 1000, and pass the game!`_
_`0. Exit.`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto a igual a 2, coloca no ecrã da nossa segunda opção: 2. Fighting monsters area.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A terceira linha de código coloca no ecrã o texto "1. Low-level Monster —— Life 20, Attack 10, Gold coins 50" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quarta linha de código coloca no ecrã o texto "2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã o texto "3. Advanced Monster —— Life 400, Attack 100, Gold coins 200" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã o texto "4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã o texto "5. Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A oitava linha de código coloca no ecrã o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável b através do operador de extração >>.

**Código:**

`if(b == 1){`
  `int Life1 = 20, Attack1 = 10;`
  `int Dodge1 = Dodge;`
  `cout << "Low-level Monster —— Life 20, Attack 10, Gold coins 50" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << "Start! You VS Low-level Monster" << endl;`
  `while(Life > 0){`
    `cout << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << "Your life：" << Life << endl;`
      `cout << "Monster life: " << Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout << "Your life：" << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}`
    `}else{`
      `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;`
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 50;`
      `cout << "Congratulations on getting 50 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Resultado:**

_`Low-level Monster —— Life 20, Attack 10, Gold coins 50`_
_`Your attack power: 10 Life: 30`_
_`Start! You VS Low-level Monster`_
_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 1, coloca no ecrã da nossa primeira opção: 1. Low-level Monster —— Life 20, Attack 10, Gold coins 50.
- int Life1 = 20 é a definição de uma variável "Life1" do Low-level Monster com o valor inicial igual a 20 e Attack1 = 10 é a definição de uma variável "Attack1" do Low-level Monster com o valor inicial igual a 10.
- int Dodge1 = Dodge é a definição de uma variável "Dodge1" do Low-level Monster com o valor inicial igual a Dodge.
- A quarta linha de código coloca no ecrã o texto "Low-level Monster —— Life 20, Attack 10, Gold coins 50" seguido do manipulador de saída de dados endl, seguido do texto "Your attack power: " concatenado com o conteúdo da variável Attack, seguido do texto "Life: " concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl, seguido do texto "Start! You VS Low-level Monster" e seguido do manipulador de saída de dados endl.
- while() significa "sempre entre no loop". Ou seja, toda vez que a condição for testada, Life maior do que 0 (no início, e sempre que um passo terminar), ela vai dar verdadeira e o loop vai continuar.
- A sexta linha de código coloca no ecrã o texto "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5", seguido do manipulador de saída de dados endl e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado para a variável c através do operador de extração >>.
- Quanto c igual a 1, subtrai o valor de Attack1 do valor de Life, subtrai o valor de Attack do valor de Life1, coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge maior do que 0, coloca no ecrã o texto "Dodge success." seguido do manipulador de saída de dados endl. Dodge decremento, subtrai 5 valor do valor de Life1 e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 mais 5 seguido do texto " - 5 = " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge igual a 0, coloca no ecrã o texto "Dodge failure. Being attacked!" seguido do manipulador de saída de dados endl. Subtrai o valor de Attack1 do valor de Life e coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life e seguido do manipulador de saída de dados endl e coloca o texto "Monster life: " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Caso a condição for falsa, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl.
- Quanto Life menor ou igual a 0, coloca no ecrã o texto "You are dead." seguido do manipulador de saída de dados endl.
- Quanto Life1 menor ou igual a 0, coloca no ecrã o texto "Monster is dead." seguido do manipulador de saída de dados endl. Soma 50 valor do valor de Goldcoins e coloca no ecrã o texto "Congratulations on getting 50 gold coins." seguido do manipulador de saída de dados endl.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c menor ou igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- A função system() chama o console do sistema operacional e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0).

**Código:**

`else if(b == 2){`
  `int Life1 = 100, Attack1 = 25;`
  `int Dodge1 = Dodge;`
  `cout << "Intermediate Monster —— Life 100, Attack 25, Gold coins 100" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << "Start! You VS Intermediate Monster" << endl;`
  `while( Life > 0){`
    `cout << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << "Your life: " << Life << endl;`
      `cout << "Monster life: " << Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout << "Your life: " << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}`
    `}else{`
      `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;`
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 100;`
      `cout << "Congratulations on getting 100 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Resultado:**

_`Intermediate Monster —— Life 100, Attack 25, Gold coins 100`_
_`Your attack power: 10 Life: 30`_
_`Start! You VS Intermediate Monster`_
_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 2, coloca no ecrã da nossa primeira opção: 2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100.
- int Life1 = 100 é a definição de uma variável "Life1" do Intermediate Monster com o valor inicial igual a 100 e Attack1 = 25 é a definição de uma variável "Attack1" do Intermediate Monster com o valor inicial igual a 25. 
- int Dodge1 = Dodge é a definição de uma variável "Dodge1" do Intermediate Monster com o valor inicial igual a Dodge.
- A quarta linha de código coloca no ecrã o texto "Intermediate Monster —— Life 100, Attack 25, Gold coins 100" seguido do manipulador de saída de dados endl, seguido do texto "Your attack power: " concatenado com o conteúdo da variável Attack, seguido do texto "Life: " concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl, seguido do texto "Start! You VS Intermediate Monster" e seguido do manipulador de saída de dados endl.
- while() significa "sempre entre no loop". Ou seja, toda vez que a condição for testada, Life maior do que 0 (no início, e sempre que um passo terminar), ela vai dar verdadeira e o loop vai continuar.
- A sexta linha de código coloca no ecrã o texto "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5", seguido do manipulador de saída de dados endl e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado para a variável c através do operador de extração >>.
-  Quanto c igual a 1, subtrai o valor de Attack1 do valor de Life, subtrai o valor de Attack do valor de Life1, coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge maior do que 0, coloca no ecrã o texto "Dodge success." seguido do manipulador de saída de dados endl. Dodge decremento, subtrai 5 valor do valor de Life1 e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 mais 5 seguido do texto " - 5 = " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge igual a 0, coloca no ecrã o texto "Dodge failure. Being attacked!" seguido do manipulador de saída de dados endl. Subtrai o valor de Attack1 do valor de Life e coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life e seguido do manipulador de saída de dados endl e coloca o texto "Monster life: " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Caso a condição for falsa, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl.
- Quanto Life menor ou igual a 0, coloca no ecrã o texto "You are dead." seguido do manipulador de saída de dados endl.
- Quanto Life1 menor ou igual a 0, coloca no ecrã o texto "Monster is dead." seguido do manipulador de saída de dados endl. Soma 100 valor do valor de Goldcoins e coloca no ecrã o texto "Congratulations on getting 100 gold coins." seguido do manipulador de saída de dados endl.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c menor ou igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- A função system() chama o console do sistema operacional e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0). 

**Código:**

`else if(b == 3){`
  `int Life1 = 400, Attack1 = 100;`
  `int Dodge1 = Dodge;`
  `cout << "Advanced Monster —— Life 400, Attack 10, Gold coins 200" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << "Start! You VS Advanced Monster" << endl;`
  `while(Life > 0){`
    `cout << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << "Your life：" << Life << endl;`
      `cout << "Monster life: "<< Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout << "Your life：" << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}`
    `}else{`
       `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;                `
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 200;`
      `cout << "Congratulations on getting 200 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Resultado:**

_`Advanced Monster —— Life 400, Attack 10, Gold coins 200`_
_`Your attack power: 10 Life: 30`_
_`Start! You VS Advanced Monster`_
_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 3, coloca no ecrã da nossa primeira opção: 3. Advanced Monster —— Life 400, Attack 100, Gold coins 200.
- int Life1 = 400 é a definição de uma variável "Life1" do Advanced Monster com o valor inicial igual a 400 e Attack1 = 100 é a definição de uma variável "Attack1" do Advanced Monster com o valor inicial igual a 100. 
- int Dodge1 = Dodge é a definição de uma variável "Dodge1" do Advanced Monster com o valor inicial igual a Dodge.
- A quarta linha de código coloca no ecrã o texto "Advanced Monster —— Life 400, Attack 10, Gold coins 200" seguido do manipulador de saída de dados endl, seguido do texto "Your attack power: " concatenado com o conteúdo da variável Attack, seguido do texto "Life: " concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl, seguido do texto "Start! You VS Advanced Monster" e seguido do manipulador de saída de dados endl.
- while() significa "sempre entre no loop". Ou seja, toda vez que a condição for testada, Life maior do que 0 (no início, e sempre que um passo terminar), ela vai dar verdadeira e o loop vai continuar.
- A sexta linha de código coloca no ecrã o texto "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5", seguido do manipulador de saída de dados endl e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado para a variável c através do operador de extração >>.
-  Quanto c igual a 1, subtrai o valor de Attack1 do valor de Life, subtrai o valor de Attack do valor de Life1, coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge maior do que 0, coloca no ecrã o texto "Dodge success." seguido do manipulador de saída de dados endl. Dodge decremento, subtrai 5 valor do valor de Life1 e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 mais 5 seguido do texto " - 5 = " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge igual a 0, coloca no ecrã o texto "Dodge failure. Being attacked!" seguido do manipulador de saída de dados endl. Subtrai o valor de Attack1 do valor de Life e coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life e seguido do manipulador de saída de dados endl e coloca o texto "Monster life: " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Caso a condição for falsa, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl.
- Quanto Life menor ou igual a 0, coloca no ecrã o texto "You are dead." seguido do manipulador de saída de dados endl.
- Quanto Life1 menor ou igual a 0, coloca no ecrã o texto "Monster is dead." seguido do manipulador de saída de dados endl. Soma 200 valor do valor de Goldcoins e coloca no ecrã o texto "Congratulations on getting 200 gold coins." seguido do manipulador de saída de dados endl.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c menor ou igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- A função system() chama o console do sistema operacional e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0).

**Código:**

`else if(b == 4){`
  `int Life1 = 1000, Attack1 = 500;`
  `int Dodge1 = Dodge;`
  `cout << "Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" << endl << "Your attack power: " << Attack << " " << "Life: "<< Life << endl << "Start! You VS Ultimate Monster" << endl;`
  `while(Life > 0){`
    `cout << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << "Your life: " << Life << endl;`
      `cout << "Monster life: " << Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success."<<endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster Life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout <<  "Your life: " << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}                  `
    `}else{`
      `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;`
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 500;`
      `cout << "Congratulations on getting 500 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Resultado:**

_`Ultimate Monster —— Life 1000, Attack 500, Gold coins 500`_
_`Your attack power: 10 Life: 30`_
_`Start! You VS Ultimate Monster`_
_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 4, coloca no ecrã da nossa primeira opção: 4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500.
- int Life1 = 1000 é a definição de uma variável "Life1" do Ultimate Monster com o valor inicial igual a 1000 e Attack1 = 500 é a definição de uma variável "Attack1" do Ultimate Monster com o valor inicial igual a 500. 
- int Dodge1 = Dodge é a definição de uma variável "Dodge1" do Ultimate Monster com o valor inicial igual a Dodge.
- A quarta linha de código coloca no ecrã o texto "Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" seguido do manipulador de saída de dados endl, seguido do texto "Your attack power: " concatenado com o conteúdo da variável Attack, seguido do texto "Life: " concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl, seguido do texto "Start! You VS Ultimate Monster" e seguido do manipulador de saída de dados endl.
- while() significa "sempre entre no loop". Ou seja, toda vez que a condição for testada, Life maior do que 0 (no início, e sempre que um passo terminar), ela vai dar verdadeira e o loop vai continuar.
- A sexta linha de código coloca no ecrã o texto "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5", seguido do manipulador de saída de dados endl e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado para a variável c através do operador de extração >>.
-  Quanto c igual a 1, subtrai o valor de Attack1 do valor de Life, subtrai o valor de Attack do valor de Life1, coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge maior do que 0, coloca no ecrã o texto "Dodge success." seguido do manipulador de saída de dados endl. Dodge decremento, subtrai 5 valor do valor de Life1 e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 mais 5 seguido do texto " - 5 = " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge igual a 0, coloca no ecrã o texto "Dodge failure. Being attacked!" seguido do manipulador de saída de dados endl. Subtrai o valor de Attack1 do valor de Life e coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life e seguido do manipulador de saída de dados endl e coloca o texto "Monster life: " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Caso a condição for falsa, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl.
- Quanto Life menor ou igual a 0, coloca no ecrã o texto "You are dead." seguido do manipulador de saída de dados endl.
- Quanto Life1 menor ou igual a 0, coloca no ecrã o texto "Monster is dead." seguido do manipulador de saída de dados endl. Soma 500 valor do valor de Goldcoins e coloca no ecrã o texto "Congratulations on getting 500 gold coins." seguido do manipulador de saída de dados endl.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c menor ou igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- A função system() chama o console do sistema operacional e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0).

**Código:**

`else if(b == 5){`
  `int Life1 = 5000, Attack1 = 1000;`
  `int Dodge1 = Dodge;`
  `cout << "Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" << endl << "Your Attack: " << Attack << " " << "Life: " << Life << endl << "Start! You VS Devil" << endl;`
  `while(Life > 0){`
    `cout << "1. Attack 2. Dodge (" << Dodge1 << ") can make Devil life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << "Your life: " << Life << endl;`
      `cout << "Devil life: " << Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Devil life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge==0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout << "Your life: " << Life << endl;`
        `cout << "Devil life: " << Life1 << endl;`
      `}`
    `}else{`
      `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead."<< endl;`
      `system("pause");`
      `return 0;`
    `}else if(Life1 <= 0){`
      `cout << "Devil is dead." << endl;`
      `Goldcoins += 1000;`
      `cout << "Congratulations on defeating the Devil and passing the game!" << endl;`
      `system("pause");`
      `return 0;`
    `}`
  `} `
`}`

**Resultado:**

_`Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!`_
_`Your Attack: 10 Life: 30`_
_`Start! You VS Devil`_
_`1. Attack 2. Dodge (3) can make Devil life -5`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 5, coloca no ecrã da nossa primeira opção: 5. Devil —— Life 5000, Attack 1000, Gold coins 1000, and pass the game!.
- int Life1 = 5000 é a definição de uma variável "Life1" do Devil com o valor inicial igual a 5000 e Attack1 = 1000 é a definição de uma variável "Attack1" do Devil com o valor inicial igual a 1000. 
- int Dodge1 = Dodge é a definição de uma variável "Dodge1" do Devil com o valor inicial igual a Dodge.
- A quarta linha de código coloca no ecrã o texto "Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" seguido do manipulador de saída de dados endl, seguido do texto "Your attack power: " concatenado com o conteúdo da variável Attack, seguido do texto "Life: " concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl, seguido do texto "Start! You VS Devil" e seguido do manipulador de saída de dados endl.
- while() significa "sempre entre no loop". Ou seja, toda vez que a condição for testada, Life maior do que 0 (no início, e sempre que um passo terminar), ela vai dar verdadeira e o loop vai continuar.
- A sexta linha de código coloca no ecrã o texto "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5", seguido do manipulador de saída de dados endl e seguido do texto "Enter: ".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado para a variável c através do operador de extração >>.
-  Quanto c igual a 1, subtrai o valor de Attack1 do valor de Life, subtrai o valor de Attack do valor de Life1, coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life seguido do manipulador de saída de dados endl e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge maior do que 0, coloca no ecrã o texto "Dodge success." seguido do manipulador de saída de dados endl. Dodge decremento, subtrai 5 valor do valor de Life1 e coloca no ecrã o texto "Monster life: " concatenado com o conteúdo da variável Life1 mais 5 seguido do texto " - 5 = " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Quanto c igual a 2 e o valor de Dodge igual a 0, coloca no ecrã o texto "Dodge failure. Being attacked!" seguido do manipulador de saída de dados endl. Subtrai o valor de Attack1 do valor de Life e coloca no ecrã o texto "Your life：" concatenado com o conteúdo da variável Life e seguido do manipulador de saída de dados endl e coloca o texto "Monster life: " concatenado com o conteúdo da variável Life1 e seguido do manipulador de saída de dados endl.
- Caso a condição for falsa, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl.
- Quanto Life menor ou igual a 0, coloca no ecrã o texto "You are dead." seguido do manipulador de saída de dados endl.
- Quanto Life1 menor ou igual a 0, coloca no ecrã o texto "Devil is dead." seguido do manipulador de saída de dados endl. Soma 1000 valor do valor de Goldcoins e coloca no ecrã o texto "Congratulations on defeating the Devil and passing the game!" seguido do manipulador de saída de dados endl.
- A função system() chama o console do sistema operacional e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0).

**Código:**

`else if(b == 0){`
  `break;`
`}`

**Resultado:**

_`1. Purchase equipment and restore life.`_
_`2. Fighting monsters area.`_
_`3. Personal information.`_
_`4. Exit the game.`_
_`Enter: `_

**Explicação:**

- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto b igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.