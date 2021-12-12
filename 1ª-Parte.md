**Código:**

`if(a == 1){`
  `while(1){`
    `cout << endl << "Your information: (Life), (Attack), (Gold coins)" << endl;`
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

- 

**Código:**

`if(b == 1 && Goldcoins >= 10){`
  `while(1){`
    `cout << endl << "1. Stone sword —— 10 gold coins + 5" << endl;`
    `cout << "2. Iron sword —— 50 gold coins + 25" << endl;`
    `cout << "3. Golden sword —— 200 gold coins + 100" << endl;`
    `cout << "4. Diamond sword —— 1000 gold coins + 500" << endl;`
    `cout << "0. Exit." << endl << "Enter：";`
     `cin >> c;`
    `if(c == 1 && Goldcoins >= 10){`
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
      `cout << "Not enough gold coins." << endl << endl;`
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

- 

**Código:**
         
`else if(b == 2 && Goldcoins >= 10){`
  `Life = LifeLimit;`
  `Goldcoins -= 10;`
  `cout << "Life = " << LifeLimit << endl;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Life = 30`_

_`Your information: (Life), (Attack), (Gold coins)`_
_`1. Arms, gold coins >= 10`_
_`2. Life, 10 gold coins to fill up`_
_`3. Life limit, gold coins >= 40`_
_`4. Dodge, gold coins >= 15`_
_`0. Exit.`_
_`Enter：`_

**Explicação:**

- 

**Código:**

`else if(b == 3 && Goldcoins >= 40){`
  `while(1){`
    `cout << endl << "1. Level 1 Life limit —— 40 gold coins + 10" << endl;`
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
      `break;              `
    `}else{`
      `cout << "Not enough gold coins." << endl << endl;`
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

- 

**Código:**

`else if(b == 4 && Goldcoins >= 15){`
  `while(1){`
    `cout << endl << "1. Livel 1 Dodge —— 15 gold coins + 1" << endl;`
    `cout << "2. Livel 2 Dodge —— 150 gold coins + 10" << endl;`
    `cout << "3. Livel 3 Dodge ——300 gold coins + 20" << endl;`
    `cout << "4. Livel 4 Dodge ——1500 gold coins + 100" << endl;`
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
    `}else{`
      `cout << "Not enough gold coins." << endl << endl;`
    `}`
  `}`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`1. Livel 1 Dodge —— 15 gold coins + 1`_
_`2. Livel 2 Dodge —— 150 gold coins + 10`_
_`3. Livel 3 Dodge ——300 gold coins + 20`_
_`4. Livel 4 Dodge ——1500 gold coins + 100`_
_`0. Exit.`_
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

**Código:**

`else{`
  `cout << "Not enough gold coins." <<endl;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`Not enough gold coins.`_

_`Your information: (Life), (Attack), (Gold coins)`_
_`1. Arms, gold coins >= 10`_
_`2. Life, 10 gold coins to fill up`_
_`3. Life limit, gold coins >= 40`_
_`4. Dodge, gold coins >= 15`_
_`0. Exit.`_
_`Enter：`_

**Explicação:**

- 