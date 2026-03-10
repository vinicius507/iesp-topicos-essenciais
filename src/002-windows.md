# Lista de Exercício 002: Windows

1. Você encontra-se na pasta "Documents", quais os comandos necessários para criar a seguinte estrutura de pastas:

```plaintext
.
└── Disciplina_TEP
    ├── Logica_Matematica
    │   ├── Exercicios
    │   ├── Leitura
    │   └── Material_Professor
    └── Projeto
        ├── Curto_Prazo
        └── Longo_Prazo
```

Comandos necessários:

```cmd
C:\Users\Vinicius\Documents>mkdir Disciplina_TEP\Logica_Matematica\Exercicios
C:\Users\Vinicius\Documents>mkdir Disciplina_TEP\Logica_Matematica\Leitura
C:\Users\Vinicius\Documents>mkdir Disciplina_TEP\Logica_Matematica\Material_Professor
C:\Users\Vinicius\Documents>mkdir Disciplina_TEP\Projeto\Curto_Prazo
C:\Users\Vinicius\Documents>mkdir Disciplina_TEP\Projeto\Longo_Prazo
```

2. Qual é o seu prompt de comando agora?

```cmd
C:\Users\Vinicius\Documents>
```

3. Qual o comando para limpar a tela?

```cmd
C:\Users\Vinicius\Documents>cls
```

4. Qual o comando para exibir uma ajuda no Shell?

```cmd
C:\Users\Vinicius\Documents>help
```

5. Qual o comando para exibir todos os parâmetros do comando "DIR"?

```cmd
C:\Users\Vinicius\Documents>dir /?
```

6. Qual o comando para entrar na pasta "Disciplina_TEP"?

```cmd
C:\Users\Vinicius\Documents>cd Disciplina_TEP
```

7. Qual é a tecla de atalho para exibir todos os comandos já realizados?

```cmd
F7
```

8. Qual o comando para exibir todas as pastas que foram criadas a partir da pasta "Disciplina_TEP"?

```cmd
C:\Users\Vinicius\Documents\Disciplina_TEP>tree
Listagem de caminhos de pasta
O número de série do volume é B83D-C603
C:.
├───Logica_Matematica
│   ├───Exercicios
│   ├───Leitura
│   └───Material_Professor
└───Projeto
    ├───Curto_Prazo
    └───Longo_Prazo
```

9. Qual o comando para exibir todas as pastas e arquivos que foram criadas a partir da pasta "Disciplina_TEP"?

```cmd
C:\Users\Vinicius\Documents\Disciplina_TEP>tree /f
Listagem de caminhos de pasta
O número de série do volume é B83D-C603
C:.
├───Logica_Matematica
│   ├───Exercicios
│   ├───Leitura
│   └───Material_Professor
└───Projeto
    ├───Curto_Prazo
    └───Longo_Prazo
```

10. Qual o comando para entrar na pasta "Logica_Matematica"?

```cmd
C:\Users\Vinicius\Documents\Disciplina_TEP>cd Logica_Matematica
```

11. Qual o comando para sair da pasta "Logica_Matematica" e voltar para pasta "Documents"

```cmd
C:\Users\Vinicius\Documents\Disciplina_TEP\Logica_Matematica>cd ..\..
```

12. Qual o comando para excluir a pasta "Curto_Prazo"?

```cmd
C:\Users\Vinicius\Documents>rmdir Disciplina_TEP\Projeto\Curto_Prazo
```

13. Qual o comando para voltar para a pasta "Documents"?

```cmd
C:\Users\Vinicius\Documents>cd .
```

14. Qual o comando para exibir toda a estrutura de pasta existente na pasta "Projeto"?

```cmd
C:\Users\Vinicius\Documents>tree Disciplina_TEP\Projeto
Listagem de caminhos de pasta
O número de série do volume é B83D-C603
C:\USERS\VINICIUS\DOCUMENTS\DISCIPLINA_TEP\PROJETO
└───Longo_Prazo
```

15. Qual o comando para excluir a pasta "Projeto" e todas as suas subpastas de maneira silenciosa?

```cmd
C:\Users\Vinicius\Documents>rmdir /s /q Disciplina_TEP\Projeto
```

16. Qual o comando para excluir a pasta "Disciplina_TEP" e todas as suas subpastas e arquivo de maneira silenciosa?

```cmd
C:\Users\Vinicius\Documents>rmdir /s /q Disciplina_TEP
```

17. Qual o comando para sair do shell do Windows?

```cmd
C:\Users\Vinicius\Documents>exit
```

18. Qual a função do comando `CD \`?

Volta para o diretório raiz da unidade atual (ex: `C:\`)

19. Qual a função do comando: "tree d:\ /f"?

Exibe a estrutura de pastas e arquivos da unidade D:, com a flag para listar todos os arquivos (/f)

20. Qual a função do comando "tree \"?

Exibe a estrutura de pastas a partir do diretório raiz da unidade atual (sem mostrar arquivos, apenas pastas)
