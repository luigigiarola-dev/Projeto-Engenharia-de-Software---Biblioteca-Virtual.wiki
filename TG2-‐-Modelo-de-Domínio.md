# TG2 - Modelo de Negócio: Modelagem de Domínio

## 1. Introdução

Este documento apresenta a modelagem de domínio do projeto **Biblioteca Virtual**, elaborada com a ferramenta [draw.io](https://www.drawio.com/). O diagrama representa as entidades do negócio, seus atributos e os relacionamentos entre elas, com base nos casos de uso do sistema.

## 2. Diagrama de domínio

<!-- Arraste o PNG exportado do draw.io para cá. O GitHub vai gerar a tag <img> automaticamente. -->
<img width="1000" alt="Modelo de Domínio - Biblioteca Virtual" src="<img width="2202" height="1786" alt="sequencia_UC01_realizar_leitura drawio" src="https://github.com/user-attachments/assets/79d5b372-f278-4549-8280-06be0b9669b2" />" />

## 3. Classes

| Classe | Descrição | Atributos |
| :--- | :--- | :--- |
| **Obra** | Livro ou material disponibilizado no acervo da biblioteca. | id, titulo, dataPublicacao, sinopse, idioma, disponibilidade, arquivoDigital |
| **Autor** | Pessoa responsável pela criação da obra. | id, nome |
| **Gênero** | Categoria literária que classifica a obra. | id, nome |
| **Distribuidora** | Empresa que distribui a obra. | id, nome |
| **Leitor** | Usuário que consulta, lê e interage com as obras. | id, nome, email, senha |
| **Bibliotecário** | Usuário responsável por gerenciar o acervo (incluir, atualizar e excluir obras). | id, nome, email, senha |
| **Comentário** | Texto que o leitor registra sobre uma obra durante a leitura. | id, texto, dataHora |
| **Avaliação** | Nota atribuída pelo leitor a uma obra. | id, nota, dataHora |
| **Leitura** | Registro do progresso do leitor em uma obra, usado para retomar a leitura de onde parou. | ultimaPagina, dataUltimaLeitura |
| **Resumo (IA)** | Resumo de uma obra gerado por inteligência artificial a pedido do leitor. | id, conteudo, dataGeracao |
| **Questionário (IA)** | Conjunto de questões sobre uma obra, gerado por inteligência artificial. | id, dataGeracao |
| **Questão** | Pergunta que compõe um questionário. | enunciado, alternativas, respostaCorreta |

## 4. Relacionamentos

| Relacionamento | Multiplicidade | Descrição |
| :--- | :--- | :--- |
| Autor **escreve** Obra | 1 para * | Um autor pode escrever várias obras. |
| Gênero **classifica** Obra | 1 para * | Um gênero classifica várias obras. |
| Distribuidora **distribui** Obra | 1 para * | Uma distribuidora distribui várias obras. |
| Bibliotecário **cadastra** Obra | 1 para * | Um bibliotecário cadastra várias obras no acervo. |
| Leitor **salva** Obra | * para * | Um leitor pode salvar várias obras, e uma obra pode ser salva por vários leitores. |
| Leitor **escreve** Comentário | 1 para * | Um leitor pode escrever vários comentários. |
| Obra **recebe** Comentário | 1 para * | Uma obra pode receber vários comentários. |
| Leitor **faz** Avaliação | 1 para * | Um leitor pode avaliar várias obras. |
| Obra **recebe** Avaliação | 1 para * | Uma obra pode receber várias avaliações. |
| Leitor **realiza** Leitura | 1 para * | Um leitor possui um registro de leitura para cada obra que lê. |
| Obra **registra** Leitura | 1 para * | Uma obra pode ter registros de leitura de vários leitores. |
| Leitor **solicita** Resumo | 1 para * | Um leitor pode solicitar vários resumos. |
| Obra **possui** Resumo | 1 para * | Uma obra pode ter vários resumos gerados. |
| Leitor **solicita** Questionário | 1 para * | Um leitor pode solicitar vários questionários. |
| Obra **possui** Questionário | 1 para * | Uma obra pode ter vários questionários gerados. |
| Questionário **contém** Questão | 1 para 1..* (composição) | Um questionário é composto por uma ou mais questões. Se o questionário for excluído, suas questões também são. |

## 5. Relação com os casos de uso

| Caso de uso | Classes envolvidas |
| :--- | :--- |
| Consultar obras | Obra, Autor, Gênero, Avaliação |
| Realizar leitura | Leitor, Obra, Leitura |
| Adicionar comentários | Leitor, Obra, Comentário |
| Salvar livros | Leitor, Obra |
| Resumir obras com IA | Leitor, Obra, Resumo |
| Gerar questionários com IA | Leitor, Obra, Questionário, Questão |
| Incluir, atualizar e excluir obras | Bibliotecário, Obra, Autor, Gênero, Distribuidora |

## 6. Arquivo editável

O diagrama pode ser editado no draw.io a partir do arquivo `modelo_dominio_biblioteca.drawio`, disponível no repositório.