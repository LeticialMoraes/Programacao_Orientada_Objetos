# Programação Orientada a Objetos

Repositório contendo o projeto desenvolvido durante a disciplina de **Programação Orientada a Objetos** do Instituto Nacional de Telecomunicações (Inatel).

É um sistema de cadastro de alunos em **Java**, executado no terminal, que salva os dados em um arquivo de texto.

---

## Funcionalidades

- Cadastrar, editar e remover alunos
- Listar os alunos na ordem de cadastro ou em ordem alfabética
- Mostrar a quantidade de alunos cadastrados
- Validar os dados informados com uma exceção própria

## Conceitos aplicados

| Conceito | Onde aparece |
|---|---|
| Encapsulamento | Atributos privados com getters e setters em `Aluno` |
| Interface | `Matriculado`, implementada por `Aluno` |
| Ordenação | `Aluno` implementa `Comparable` |
| Exceções | `DadoInvalidoException` |
| Membro estático | Contador de alunos em `Faculdade` |
| Leitura e escrita de arquivos | Classe `Arquivo` |

## Como rodar

```bash
git clone https://github.com/LeticialMoraes/Programacao_Orientada_Objetos.git
cd Programacao_Orientada_Objetos/ProjetoPOO
javac -encoding UTF-8 -d out/production/ProjetoPOO src/*.java
java -cp out/production/ProjetoPOO Main
```

Execute a partir da pasta `ProjetoPOO`, onde fica o arquivo de dados `Teste.txt`.
