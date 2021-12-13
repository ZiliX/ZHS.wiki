**Código:**

`if(a == 1){`
  `while(1){`
    `cout << "Your information: (Life), (Attack), (Gold coins)" << endl;`
    `cout << "1. Arms, gold coins >= 10" << endl;`
    `cout << "2. Life, 10 gold coins to fill up" << endl;`
    `cout << "3. Life limit, gold coins >= 40" << endl;`
    `cout << "4. Dodge, gold coins >= 15" << endl;`
    `cout << "0. Exit." << endl << "Enetr：";`
     `cin >> b;`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Your information: (Life), (Attack), (Gold coins)`_
_`1. Arms, gold coins >= 10`_
_`2. Life, 10 gold coins to fill up`_
_`3. Life limit, gold coins >= 40`_
_`4. Dodge, gold coins >= 15`_
_`0. Exit.`_
_`Enter：`_

**Explicação:**

- A primeira linha de código apresenta quanto a igual a 1, coloca no ecrã da nossa primeira opção: 1. Purchase equipment and restore life.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A terceira linha de código coloca no ecrã o texto "Your information: (Life), (Attack), (Gold coins)" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quarta linha de código coloca no ecrã o texto "1. Arms, gold coins >= 10" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã o texto "2. Life, 10 gold coins to fill up" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã o texto "3. Life limit, gold coins >= 40" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã o texto "4. Dodge, gold coins >= 15" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A oitava linha de código coloca no ecrã o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã e seguido do texto "Enter：".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável b através do operador de extração >>.

**Código:**

`if(b == 1 && Goldcoins >= 10){`
  `while(1){`
    `cout << "1. Stone sword —— 10 gold coins + 5" << endl;`
    `cout << "2. Iron sword —— 50 gold coins + 25" << endl;`
    `cout << "3. Golden sword —— 200 gold coins + 100" << endl;`
    `cout << "4. Diamond sword —— 1000 gold coins + 500" << endl;`
    `cout << "0. Exit." << endl << "Enter：";`
     `cin >> c;`
    `if(c == 1){`
      `Attack += 5;`
      `Goldcoins -= 10;`
      `cout << "Attack: " << Attack-5 << " + 5 = " << Attack << endl;`
    `}else if(c == 2 && Goldcoins >= 50){`
      `Attack += 25;`
      `Goldcoins -= 50;`
      `cout << "Attack: " << Attack-25 << " + 25 = " << Attack << endl;`
    `}else if(c == 3 && Goldcoins >= 200){`
      `Attack += 100;`
      `Goldcoins -= 200;`
      `cout << "Attack: " << Attack-100 << " + 100 = " << Attack << endl;`
    `}else if(c == 4 && Goldcoins >= 1000){`
      `Attack += 500;`
      `Goldcoins -= 1000;`
      `cout << "Attack: " << Attack-500 << " + 500 = " << Attack << endl;`
     `}else if(c == 0){`
      `break;`
     `}else if(c > 4){`
      `cout << "There is no such option." << endl;`
     `}else{`
      `cout << "Not enough gold coins." << endl;`
    `}`
  `} `
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Stone sword —— 10 gold coins + 5`_
_`2. Iron sword —— 50 gold coins + 25`_
_`3. Golden sword —— 200 gold coins + 100`_
_`4. Diamond sword —— 1000 gold coins + 500`_
_`0. Exit.`_
_`Enter：`_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 1 e Goldcoins maior ou igual a 10, coloca no ecrã da nossa primeira opção: 1. Arms, gold coins >= 10.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A terceira linha de código coloca no ecrã o texto "1. Stone sword —— 10 gold coins + 5" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quarta linha de código coloca no ecrã o texto "2. Iron sword —— 50 gold coins + 25" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã o texto "3. Golden sword —— 200 gold coins + 100" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã o texto "4. Diamond sword —— 1000 gold coins + 500" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã e seguido do texto "Enter：".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável c através do operador de extração >>.
- Quanto c igual a 1, soma 5 valor do valor de Attack, subtrai 10 valor do valor de Goldcoins e coloca no ecrã o texto "Attack: " concatenado com o conteúdo da variável Attack menos 5 seguido do texto " + 5 = " concatenado com o conteúdo da variável Attack e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 2 e Goldcoins maior ou igual a 50, soma 25 valor do valor de Attack, subtrai 50 valor do valor de Goldcoins e coloca no ecrã o texto "Attack: " concatenado com o conteúdo da variável Attack menos 25 seguido do texto " + 25 = " concatenado com o conteúdo da variável Attack e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 3 e Goldcoins maior ou igual a 200, soma 100 valor do valor de Attack, subtrai 200 valor do valor de Goldcoins e coloca no ecrã o texto "Attack: " concatenado com o conteúdo da variável Attack menos 100 seguido do texto " + 100 = " concatenado com o conteúdo da variável Attack e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 4 e Goldcoins maior ou igual a 1000, soma 500 valor do valor de Attack, subtrai 1000 valor do valor de Goldcoins, e coloca no ecrã o texto "Attack: " concatenado com o conteúdo da variável Attack menos 500 seguido do texto " + 500 = " concatenado com o conteúdo da variável Attack e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- Quanto c maior do que 4, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Caso a condição for falsa, coloca no ecrã o texto "Not enough gold coins." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.

**Código:**
         
`else if(b == 2 && Goldcoins >= 10){`
  `Life = LifeLimit;`
  `Goldcoins -= 10;`
  `cout << "Life = " << LifeLimit << endl;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Life = 30`_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 2 e Goldcoins maior ou igual a 10, coloca no ecrã da nossa segunda opção: 2. Life, 10 gold coins to fill up.
- Para atribuir valor de LifeLimit a Valor de LifeLimit, subtrai 10 valor do valor de Goldcoins e coloca no ecrã o texto "Life = " concatenado com o conteúdo da variável LifeLimit seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.

**Código:**

`else if(b == 3 && Goldcoins >= 40){`
  `while(1){`
    `cout << "1. Level 1 Life limit —— 40 gold coins + 10" << endl;`
    `cout << "2. Level 2 Life limit —— 100 gold coins + 25" << endl;`
    `cout << "3. Level 3 Life limit —— 400 gold coins + 100" << endl;`
    `cout << "4. Level 4 Life limit —— 2000 gold coins + 500" << endl;`
    `cout << "0. Exit." << endl << "Enter：";`
     `cin >> c;`
    `if(c == 1){`
      `LifeLimit += 10;`
      `Life += 10;`
      `Goldcoins -= 40;`
      `cout <<"Life limit: " << LifeLimit-10 << " + 10 = " << LifeLimit << endl;`
    `}else if(c == 2 && Goldcoins >= 100){`
      `LifeLimit += 25;`
      `Life += 25;`
      `Goldcoins -= 100;`
      `cout << "Life limit: " << LifeLimit-25 << " + 25 = " << LifeLimit << endl;`
    `}else if(c == 3 && Goldcoins >= 400){`
      `LifeLimit += 100;`
      `Life += 100;`
      `Goldcoins -= 400;`
      `cout << "Life limit: " << LifeLimit-100 << " + 100 = " << LifeLimit << endl;`
    `}else if(c == 4 && Goldcoins >= 2000){`
      `LifeLimit += 500;`
      `Life += 500;`
      `Goldcoins -= 2000;`
      `cout << "Life limit: "<< LifeLimit-500 << " + 500 = " << LifeLimit << endl;`
    `}else if(c == 0){`
      `break;`
    `}else if(c > 4){`
      `cout << "There is no such option." << endl;`
    `}else{`
      `cout << "Not enough gold coins." << endl;`
    `}`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Level 1 Life limit —— 40 gold coins + 10`_
_`2. Level 2 Life limit —— 100 gold coins + 25`_
_`3. Level 3 Life limit —— 400 gold coins + 100`_
_`4. Level 4 Life limit —— 2000 gold coins + 500`_
_`0. Exit.`_
_`Enter：`_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 3 e Goldcoins maior ou igual a 40, coloca no ecrã da nossa primeira opção: 3. Life limit, gold coins >= 40.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A terceira linha de código coloca no ecrã o texto "1. Level 1 Life limit —— 40 gold coins + 10" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quarta linha de código coloca no ecrã o texto "2. Level 2 Life limit —— 100 gold coins + 25" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã o texto "3. Level 3 Life limit —— 400 gold coins + 100" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã o texto "4. Level 4 Life limit —— 2000 gold coins + 500" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã e seguido do texto "Enter：".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável c através do operador de extração >>.
- Quanto c igual a 1 e Goldcoins, soma 10 valor do valor de LifeLimit, soma 10 valor do valor de Life, subtrai 40 valor do valor de Goldcoins e coloca no ecrã o texto "Life limit: " concatenado com o conteúdo da variável LifeLimit menos 10 seguido do texto " + 10 = " concatenado com o conteúdo da variável LifeLimit e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 2 e Goldcoins maior ou igual a 100, soma 25 valor do valor de LifeLimit, soma 25 valor do valor de Life, subtrai 100 valor do valor de Goldcoins e coloca no ecrã o texto "Life limit: " concatenado com o conteúdo da variável LifeLimit menos 25 seguido do texto " + 25 = " concatenado com o conteúdo da variável LifeLimit e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 3 e Goldcoins maior ou igual a 400, soma 100 valor do valor de LifeLimit, soma 100 valor do valor de Life, subtrai 400 valor do valor de Goldcoins e coloca no ecrã o texto "Life limit: " concatenado com o conteúdo da variável LifeLimit menos 100 seguido do texto " + 100 = " concatenado com o conteúdo da variável LifeLimit e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 4 e Goldcoins maior ou igual a 2000, soma 500 valor do valor de LifeLimit, soma 500 valor do valor de Life, subtrai 2000 valor do valor de Goldcoins e coloca no ecrã o texto "Life limit: " concatenado com o conteúdo da variável LifeLimit menos 500 seguido do texto " + 500 = " concatenado com o conteúdo da variável LifeLimit e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- Quanto c maior do que 4, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Caso a condição for falsa, coloca no ecrã o texto "Not enough gold coins." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.

**Código:**

`else if(b == 4 && Goldcoins >= 15){`
  `while(1){`
    `cout << "1. Level 1 Dodge —— 15 gold coins + 1" << endl;`
    `cout << "2. Level 2 Dodge —— 150 gold coins + 10" << endl;`
    `cout << "3. Level 3 Dodge ——300 gold coins + 20" << endl;`
    `cout << "4. Level 4 Dodge ——1500 gold coins + 100" << endl;`
    `cout << "0. Exit." <<  endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Dodge += 1;`
      `Goldcoins -= 15;`
      `cout << "Avoidance: " << Dodge-1 << " + 1 = " << Dodge << endl;`
    `}else if(c == 2 && Goldcoins >= 100){`
      `Dodge += 10;`
      `Goldcoins -= 150;`
      `cout << "Avoidance: "<< Dodge-10 <<" + 10 = " << Dodge << endl;`
    `}else if(c == 3 && Goldcoins >= 400){`
      `Dodge += 20;`
      `Goldcoins -= 300;`
      `cout << "Avoidance: " << Dodge-20 << " + 20 = " << Dodge << endl;`
    `}else if(c == 4 && Goldcoins >= 2000){`
      `Dodge += 100;`
      `Goldcoins -= 1500;`
      `cout << "Avoidance: "<< Dodge-100 << " + 100 = " << Dodge << endl;`
    `}else if(c == 0){`
      `break;`
    `}else if(c > 4){`
      `cout << "There is no such option." << endl;`
    `}else{`
      `cout << "Not enough gold coins." << endl;`
    `}`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Level 1 Dodge —— 15 gold coins + 1`_
_`2. Level 2 Dodge —— 150 gold coins + 10`_
_`3. Level 3 Dodge ——300 gold coins + 20`_
_`4. Level 4 Dodge ——1500 gold coins + 100`_
_`0. Exit.`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto b igual a 4 e Goldcoins maior ou igual a 15, coloca no ecrã da nossa primeira opção: 4. Dodge, gold coins >= 15.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A terceira linha de código coloca no ecrã o texto "1. Level 1 Dodge —— 15 gold coins + 1" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quarta linha de código coloca no ecrã o texto "2. Level 2 Dodge —— 150 gold coins + 10" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã o texto "3. Level 3 Dodge ——300 gold coins + 20" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã o texto "4. Level 4 Dodge ——1500 gold coins + 100" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã e seguido do texto "Enter：".
- A instrução cin fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável c através do operador de extração >>.
- Quanto c igual a 1 e Goldcoins, soma 1 valor do valor de Dodge, subtrai 15 valor do valor de Goldcoins e coloca no ecrã o texto "Avoidance: " concatenado com o conteúdo da variável Dodge menos 1 seguido do texto " + 1 = " concatenado com o conteúdo da variável Dodge e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 2 e Goldcoins maior ou igual a 100, soma 10 valor do valor de Dodge, subtrai 150 valor do valor de Goldcoins e coloca no ecrã o texto "Avoidance: " concatenado com o conteúdo da variável Dodge menos 10 seguido do texto " + 10 = " concatenado com o conteúdo da variável Dodge e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 3 e Goldcoins maior ou igual a 400, soma 20 valor do valor de Dodge, subtrai 300 valor do valor de Goldcoins e coloca no ecrã o texto "Avoidance: " concatenado com o conteúdo da variável Dodge menos 20 seguido do texto " + 20 = " concatenado com o conteúdo da variável Dodge e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Quanto c igual a 4 e Goldcoins maior ou igual a 2000, soma 100 valor do valor de Dodge, subtrai 1500 valor do valor de Goldcoins, e coloca no ecrã o texto "Avoidance: " concatenado com o conteúdo da variável Dodge menos 100 seguido do texto " + 100 = " concatenado com o conteúdo da variável Dodge e seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto c igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break.
- Quanto c maior do que 4, coloca no ecrã o texto "There is no such option." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.
- Caso a condição for falsa, coloca no ecrã o texto "Not enough gold coins." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.

**Código:**

`else if(b == 0){`
  `break;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Purchase equipment and restore life.`_
_`2. Fighting monsters area.`_
_`3. Personal information.`_
_`4. Exit the game.`_
_`Enter: `_

**Explicação:**

- A instrução break permite sair de um ciclo mesmo que a condição ainda seja verdadeira. Quanto b igual a 0, o que significa que o ciclo vai terminar, vai escrever uma mensagem no ecrã e executar a instrução break e volta ao início.

**Código:**

`else{`
  `cout << "Not enough gold coins." << endl;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Not enough gold coins.`_

**Explicação:**

- Caso a condição for falsa, coloca no ecrã o texto "Not enough gold coins." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objeto cout a escrever no ecrã.