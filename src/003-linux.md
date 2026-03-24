# Lista de Exercício 003: Linux

1. Quais os comandos para acessar a pasta Documentos e crie a seguinte estrutura de árvore dentro dela?

```plaintext
Documentos
└── Programacao
    └── Banco_de_Dados
        ├── Banco_de_Dados
        │   ├── MySQL
        │   ├── Oracle
        │   ├── PostgreSQL
        │   └── SQLServer
        └── Linguagem
            ├── Java
            ├── JavaScript
            ├── PHP
            └── React
```

```bash
$ cd ~/Documentos
$ mkdir -p Programacao/Banco_de_Dados/{MySQL,Oracle,PostgreSQL,SQLServer}
$ mkdir -p Programacao/Linguagem/{Java,JavaScript,PHP,React}
```

2. Quais os comandos para criar os seguintes arquivos em branco apresentados na tabela abaixo dentro das respectivas pastas?

| Arquivo       | Pasta de destino |
| ------------- | ---------------- |
| Arquivo1.txt  | Java             |
| Arquivo2.docx | MySQL            |
| Arquivo3.xlsx | Oracle           |
| Arquivo4.jpg  | PHP              |
| Arquivo5.peg  | JavaScript       |
| Arquivo6.bat  | Linguagem        |
| Arquivo7.exe  | SQLServer        |
| Arquivo8.php  | React            |

```bash
$ touch ./Programacao/Linguagem/Java/Arquivo1.txt \
        ./Programacao/Banco_de_Dados/MySQL/Arquivo2.docx \
        ./Programacao/Banco_de_Dados/Oracle/Arquivo3.xlsx \
        ./Programacao/Linguagem/PHP/Arquivo4.jpg \
        ./Programacao/Linguagem/JavaScript/Arquivo5.peg \
        ./Programacao/Linguagem/Arquivo6.bat \
        ./Programacao/Banco_de_Dados/SQLServer/Arquivo7.exe \
        ./Programacao/Linguagem/React/Arquivo8.php
```

3. Quais os comandos para copiar os arquivos Arquivo1.txt, Arquivo2.docx e Arquivo3.xlsx para a pasta PHP?

```bash
$ cp ./Programacao/Linguagem/Java/Arquivo1.txt ./Programacao/Banco_de_Dados/MySQL/Arquivo2.docx ./Programacao/Banco_de_Dados/Oracle/Arquivo3.xlsx ./Programacao/Linguagem/PHP/
```

4. Quais os comandos para crie mais três pastas dentro da pasta Java, as pastas são: Projeto1, Projeto2 e Projeto3?

```bash
$ mkdir -p ./Programacao/Linguagem/Java/{Projeto1,Projeto2,Projeto3}
```

5. Qual o comando para copiar a pasta Linguagem, com toda a sua estrutura de pastas e arquivos para dentro da pasta Programação?

```bash
$ cp -r ./Programacao/Linguagem ./Programacao
cp: './Programacao/Linguagem' and './Programacao/Linguagem' are the same file
```

6. Qual o comando para altere o nome do arquivo Arquivo8.php para Arquivo8.html?

```bash
$ mv ./Programacao/Linguagem/React/Arquivo8.php ./Programacao/Linguagem/React/Arquivo8.html
```

7. Qual o comando para mostrar toda a estrutura da pasta Programacao com suas subpastas e arquivos?

```bash
$ tree ./Programacao
./Programacao/
├── Banco_de_Dados
│   ├── MySQL
│   │   └── Arquivo2.docx
│   ├── Oracle
│   │   └── Arquivo3.xlsx
│   ├── PostgreSQL
│   └── SQLServer
│       └── Arquivo7.exe
└── Linguagem
    ├── Arquivo6.bat
    ├── Java
    │   ├── Arquivo1.txt
    │   ├── Projeto1
    │   ├── Projeto2
    │   └── Projeto3
    ├── JavaScript
    │   └── Arquivo5.peg
    ├── PHP
    │   ├── Arquivo1.txt
    │   ├── Arquivo2.docx
    │   ├── Arquivo3.xlsx
    │   └── Arquivo4.jpg
    └── React
        └── Arquivo8.php

14 directories, 11 files
```

8. Qual o comando para mover o Arquivo7.exe da pasta SQLServer para a pasta Java?

```bash
$ mv ./Programacao/Banco_de_Dados/SQLServer/Arquivo7.exe ./Programacao/Linguagem/Java/
```

9. Qual o comando para criar um arquivo txt cujo conteúdo é a estrutura de pastas da pasta Programacao?

```bash
$ tree ./Programacao > estrutura.txt
```

10. Quais os comandos necessários para criar um arquivo “seunome.txt” cujo conteúdo deve ser: O nome da Faculdade Uniesp, o nome do curso, o nome da disciplina e o seu nome completo. O arquivo deve ser criado dentro da pasta Oracle?

```bash
$ cat <<EOF > ./Programacao/Banco_de_Dados/Oracle/vinicius.txt
Faculdade Uniesp
Curso: Ciência da Computação
Disciplina: Tópicos Essênciais para Programação
Vinícius de Oliveira
EOF
```

11. Quais os comandos para alterar o nome das pastas Projeto1, Projeto2 e Projeto3 para Cliente1, Cliente2 e Cliente3, respectivamente?

```bash
$ mv ./Programacao/Linguagem/Java/Projeto1 ./Programacao/Linguagem/Java/Cliente1
$ mv ./Programacao/Linguagem/Java/Projeto2 ./Programacao/Linguagem/Java/Cliente2
$ mv ./Programacao/Linguagem/Java/Projeto3 ./Programacao/Linguagem/Java/Cliente3
```

12. Qual o comando para apague a pasta Linguagem e toda a sua estrutura com seus arquivos internos?

```bash
$ rm -rf ./Programacao/Linguagem
```

13. Qual o comando para exibir o conteúdo do arquivo criado na questão 10?

```bash
$ cat ./Programacao/Banco_de_Dados/Oracle/vinicius.txt
Faculdade Uniesp
Curso: Ciência da Computação
Disciplina: Tópicos Essênciais para Programação
Vinícius de Oliveira
```

14. Quais os comandos para criar em uma única linha um arquivo de nome ajuda.txt na pasta MySQL cujo conteúdo deve ser o help dos comandos cd, cp e ls?

```bash
$ cd --help > ./Programacao/Banco_de_Dados/MySQL/ajuda.txt; \
        cp --help >> ./Programacao/Banco_de_Dados/MySQL/ajuda.txt; \
        ls --help >> ./Programacao/Banco_de_Dados/MySQL/ajuda.txt
```
