# TG2 - Modelo de Negócio

## 1. Objetivo

Este documento apresenta a **modelagem de domínio** do projeto **Biblioteca Virtual**, elaborada com a ferramenta [draw.io](https://www.drawio.com/). O diagrama representa as entidades do negócio e os relacionamentos entre elas, com base nos casos de uso do sistema.

## 2. Diagrama de domínio

<img width="1000" alt="Modelo de Domínio - Biblioteca Virtual" src="[modelo_dominio_biblioteca.drawio](https://github.com/user-attachments/files/34105282/modelo_dominio_biblioteca.drawio)" />

## 3. Entidades e atributos

| Entidade | Descrição | Atributos |
| :--- | :--- | :--- |
| **Obra** | Livro ou material disponibilizado no acervo. | id, titulo, dataPublicacao, sinopse, idioma, disponibilidade, arquivoDigital |
| **Autor** | Pessoa responsável pela criação da obra. | id, nome |
| **Gênero** | Categoria literária que classifica a obra. | id, nome |
| **Distribuidora** | Empresa que distribui a obra. | id, nome |
| **Leitor** | Usuário que consulta, lê e interage com as obras. | id, nome, email, senha |
| **Bibliotecário** | Usuário que gerencia o acervo (incluir, atualizar e excluir obras). | id, nome, email, senha |
| **Comentário** | Texto que o leitor registra sobre uma obra. | id, texto, dataHora |
| **Avaliação** | Nota atribuída pelo leitor a uma obra. | id, nota, dataHora |
| **Leitura** | Progresso do leitor em uma obra, usado para retomar de onde parou. | ultimaPagina, dataUltimaLeitura |
| **Resumo (IA)** | Resumo da obra gerado por inteligência artificial. | id, conteudo, dataGeracao |
| **Questionário (IA)** | Conjunto de questões sobre a obra, gerado por inteligência artificial. | id, dataGeracao |
| **Questão** | Pergunta que compõe um questionário. | enunciado, alternativas, respostaCorreta |

## 4. Relacionamentos

| Relacionamento | Multiplicidade | Descrição |
| :--- | :--- | :--- |
| Autor **escreve** Obra | 1 : * | Um autor escreve várias obras. |
| Gênero **classifica** Obra | 1 : * | Um gênero classifica várias obras. |
| Distribuidora **distribui** Obra | 1 : * | Uma distribuidora distribui várias obras. |
| Bibliotecário **cadastra** Obra | 1 : * | Um bibliotecário cadastra várias obras. |
| Leitor **salva** Obra | * : * | Um leitor salva várias obras, e uma obra é salva por vários leitores. |
| Leitor **escreve** Comentário | 1 : * | Um leitor escreve vários comentários. |
| Obra **recebe** Comentário | 1 : * | Uma obra recebe vários comentários. |
| Leitor **faz** Avaliação | 1 : * | Um leitor faz várias avaliações. |
| Obra **recebe** Avaliação | 1 : * | Uma obra recebe várias avaliações. |
| Leitor **realiza** Leitura | 1 : * | Um leitor tem um registro de leitura para cada obra que lê. |
| Obra **registra** Leitura | 1 : * | Uma obra tem registros de leitura de vários leitores. |
| Leitor **solicita** Resumo | 1 : * | Um leitor solicita vários resumos. |
| Obra **possui** Resumo | 1 : * | Uma obra possui vários resumos gerados. |
| Leitor **solicita** Questionário | 1 : * | Um leitor solicita vários questionários. |
| Obra **possui** Questionário | 1 : * | Uma obra possui vários questionários gerados. |
| Questionário **contém** Questão | 1 : 1..* (composição) | Um questionário é composto por uma ou mais questões, que deixam de existir se ele for excluído. |

## 5. Relação com os casos de uso

| Caso de uso | Entidades envolvidas |
| :--- | :--- |
| Consultar obras | Obra, Autor, Gênero, Avaliação |
| Realizar leitura | Leitor, Obra, Leitura |
| Adicionar comentários | Leitor, Obra, Comentário |
| Salvar livros | Leitor, Obra |
| Resumir obras com IA | Leitor, Obra, Resumo (IA) |
| Gerar questionários com IA | Leitor, Obra, Questionário (IA), Questão |
| Incluir, atualizar e excluir obras | Bibliotecário, Obra, Autor, Gênero, Distribuidora |

## 6. Ferramenta utilizada

Diagrama elaborado no [draw.io](https://www.drawio.com/).