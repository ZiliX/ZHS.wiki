**Código:**

`else if(a == 4){`
  `cout << "The game has quit.";`
  `system("pause");`
  `return 0;`
`}`

**Este programa depois compilado e executado produziria o seguinte resultado:**

_`sh: 1: pause: not found`_
_`The game has quit.`_

_`...Program finished with exit code 0`_
_`Press ENTER to exit console.`_

**Explicação:**

- A primeira linha de código apresenta quanto a igual a 4, coloca no ecrã da nossa quarta opção: 4. Exit the game.
- A primeira linha de código coloca no ecrã da nossa aplicação o texto "The game has quit." seguido do manipulador de saída de dados endl que coloca a nova linha e obriga o objecto cout a escrever no ecrã.
- A função system() chama o console do sistema operacional (se já não estiver rodando) e executa um comando neste aplicativo. No caso está chamando o comando pause do sistema operacional que fará o console ficar esperando por uma tecla e consequentemente sua aplicação esperará por isso também.
- A instrução return provoca o fim da execução da função main e (devolve) retorna o que está a seguir, neste caso o zero (0).