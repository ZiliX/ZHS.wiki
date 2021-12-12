**Código:**

`else if(a == 2){`
  `while(1){`
    `cout << "1. Low-level Monster —— Life 20, Attack 10, Gold coins 50" << endl;`
    `cout << "2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100" << endl;`
    `cout << "3. Advanced Monster —— Life 400, Attack 100, Gold coins 200" << endl;`
    `cout << "4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" << endl;`
    `cout << "5. Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" << endl;`
    `cout << "0. Exit." << endl << "Enter: ";`
     `cin >> b;`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Low-level Monster —— Life 20, Attack 10, Gold coins 50`_
_`2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100`_
_`3. Advanced Monster —— Life 400, Attack 100, Gold coins 200`_
_`4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500`_
_`5. Devil —— Life 5000, Attack 1000, Gold coins 1000, and pass the game!`_
_`0. Exit.`_
_`Enter: `_

**Explicação:**

- A primeira linha de código apresenta quanto a igual a 2, coloca no ecrã da nossa terceira opção: 2. Fighting monsters area.
- while(1) significa "sempre entre no loop". Ou seja, toda vez que a condição for testada (no início, e sempre que um passo terminar) ela vai dar verdadeira e o loop vai continuar.
- A quarta linha de código coloca no ecrã da nossa aplicação o texto "1. Low-level Monster —— Life 20, Attack 10, Gold coins 50" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A quinta linha de código coloca no ecrã da nossa aplicação o texto "2. Intermediate Monster —— Life 100, Attack 25, Gold coins 100" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A sexta linha de código coloca no ecrã da nossa aplicação o texto "3. Advanced Monster —— Life 400, Attack 100, Gold coins 200" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A sétima linha de código coloca no ecrã da nossa aplicação o texto "4. Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A oitava linha de código coloca no ecrã da nossa aplicação o texto "5. Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A nona linha de código coloca no ecrã da nossa aplicação o texto "0. Exit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã e seguido do texto "Enter: ".
- Esta instrução fica aguardar que o utilizador digite (via teclado) o valor de número inteiro. O valor digitado é extraído para a variável b através do operador de extração >>.

**Código:**

`if(b == 1){`
  `int Life1 = 20, Attack1 = 10;`
  `int Dodge1 = Dodge;`
  `cout << endl << "Low-level Monster —— Life 20, Attack 10, Gold coins 50" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << endl << "Start! You VS Low-level Monster" << endl;`
  `while(Life > 0){`
    `cout << endl << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << endl << "Your life：" << Life << endl;`
      `cout << "Monster life: "<< Life1 << endl;`
    `}else if(c == 2){`
      `if(Dodge1 > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge1 --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;`
      `}else if(Dodge1 == 0){`
        `cout << "Dodge failure. Being attacked" << endl;`
        `Life -= Attack1;`
        `cout << endl << "Your life：" << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}`
    `}else{`
      `cout << "There is no such option." << endl;`
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;    `
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 50;`
      `cout << "Congratulations on getting 50 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Low-level Monster —— Life 20, Attack 10, Gold coins 50`_
_`Your attack power: 10 Life: 30`_

_`Start! You VS Low-level Monster`_

_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- 

**Código:**

`else if(b == 2){`
  `int Life1 = 100, Attack1 = 25;`
  `int Dodge1 = Dodge;`
  `cout << endl << "Intermediate Monster —— Life 100, Attack 25, Gold coins 100" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << endl << "Start! You VS Intermediate Monster" << endl;`
  `while( Life1 > 0){`
    `cout << endl << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;`
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << endl << "Your life: " << Life << endl;`
      `cout << "Monster life: " << Life1 << endl;         `
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;            `
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked" << endl;`
        `Life -= Attack1;`
        `cout << endl << "Your life: " << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}        `
    `}else{`
      `cout << "There is no such option." << endl;       `
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;      `
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 100;`
      `cout << "Congratulations on getting 100 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}         `
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Intermediate Monster —— Life 100, Attack 25, Gold coins 100`_
_`Your attack power: 10 Life: 30`_

_`Start! You VS Intermediate Monster`_

_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- 

**Código:**

`else if(b == 3){`
  `int Life1 = 400, Attack1 = 100;`
  `int Dodge1 = Dodge;`
  `cout << endl << "Advanced Monster —— Life 400, Attack 10 , Gold coins 200" << endl << "Your attack power: " << Attack << " " << "Life: " << Life << endl << endl << "Start! You VS Advanced Monster" << endl;`
  `while(Life > 0){`
    `cout << endl << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;   `
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << endl << "Your life：" << Life << endl;`
      `cout << "Monster life: "<< Life1 << endl;      `
    `}else if(c == 2){   `
      `if(Dodge1 > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge1 --;`
        `Life1 -= 5;`
        `cout << "Monster life: " << Life1+5 << " - 5 = " << Life1 << endl;      `
      `}else if(Dodge1 == 0){`
        `cout << "Dodge failure. Being attacked" << endl;`
        `Life -= Attack1;`
        `cout << endl << "Your life：" << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}          `
    `}else{`
      `cout << "There is no such option." << endl;           `
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;             `
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 200;`
      `cout << "Congratulations on getting 200 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Advanced Monster —— Life 400, Attack 10, Gold coins 200`_
_`Your attack power: 10 Life: 30`_

_`Start! You VS Advanced Monster`_

_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter: `_

**Explicação:**

- 

**Código:**

`else if(b == 4){`
  `int Life1 = 1000, Attack1 =500;`
  `int Dodge1 = Dodge;`
  `cout << endl << "Ultimate Monster —— Life 1000, Attack 500, Gold coins 500" << endl << "Your attack power: " << Attack << " " << "Life: "<< Life << endl << endl << "Start! You VS Ultimate Monster" << endl;`
  `while(Life1 > 0){`
    `cout << endl << "1. Attack 2. Dodge (" << Dodge1 << ") can make monster life -5" << endl << "Enter: ";`
     `cin >> c;       `
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << endl << "Your life: " << Life << endl;`
      `cout << "Monster life: " << Life1 << endl;                `
    `}else if(c == 2){                  `
      `if(Dodge > 0){`
        `cout << "Dodge success."<<endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Monster Life: " << Life1+5 << " - 5 = " << Life1 << endl;                         `
      `}else if(Dodge == 0){`
        `cout << "Dodge failure. Being attacked" << endl;`
        `Life -= Attack1;`
        `cout << endl <<  "Your life: " << Life << endl;`
        `cout << "Monster life: " << Life1 << endl;`
      `}`
    `}else{`
      `cout << "There is no such option." << endl;                  `
    `}if(Life <= 0){`
      `cout << "You are dead." << endl;`
      `system("pause");`
      `return 0;               `
    `}else if(Life1 <= 0){`
      `cout << "Monster is dead." << endl;`
      `Goldcoins += 500;`
      `cout << "Congratulations on getting 500 gold coins." << endl;`
      `break;`
      `system("pause");`
    `}                     `
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Ultimate Monster —— Life 1000, Attack 500, Gold coins 500`_
_`Your attack power: 10 Life: 30`_

_`Start! You VS Ultimate Monster`_

_`1. Attack 2. Dodge (3) can make monster life -5`_
_`Enter:`_ 

**Explicação:**

- 

**Código:**

`else if(b == 5){`
  `int Life1 = 5000, Attack1 = 1000;`
  `int Dodge1 = Dodge;`
`cout << endl << "Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!" << endl << "Your Attack: " << Attack << " " << "Life: " << Life << endl << endl << "Start! You VS Devil" << endl;          `
  `while(Life1 > 0){`
    `cout << endl << "1. Attack 2. Dodge (" << Dodge1 << ") can make Devil life -5" << endl << "Enter: ";`
     `cin >> c;             `
    `if(c == 1){`
      `Life -= Attack1;`
      `Life1 -= Attack;`
      `cout << endl << "Your life: " << Life << endl;`
      `cout << "Devil life: " << Life1 << endl;              `
    `}else if(c == 2){`
      `if(Dodge > 0){`
        `cout << "Dodge success." << endl;`
        `Dodge --;`
        `Life1 -= 5;`
        `cout << "Devil life: " << Life1+5 << " - 5 = " << Life1 << endl;                  `
      `}else if(Dodge==0){`
        `cout << "Dodge failure. Being attacked!" << endl;`
        `Life -= Attack1;`
        `cout << endl << "Your life: " << Life << endl;`
        `cout << "Devil life: " << Life1 << endl;`
      `}                 `
    `}else{`
      `cout << "There is no such option." << endl;            `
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
    `}  `
  `} `
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Devil —— Life 5000, Attack 1000, Gold coins 1000，and pass the game!`_
_`Your Attack: 10 Life: 30`_

_`Start! You VS Devil`_

_`1. Attack 2. Dodge (3) can make Devil life -5`_
_`Enter: `_

**Explicação:**

- 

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

- 