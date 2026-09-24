# 📚 Projeto Biblioteca Virtual — Wiki do Sistema

> **Disciplina:** Engenharia de Software  
> **Entrega:** TG1 — Modelo de Casos de Uso (Diagrama e Especificações)

---

## 📌 Apresentação do Projeto

O projeto **Biblioteca Virtual** consiste no desenvolvimento de um sistema de gerenciamento e consulta de acervos digitais. O objetivo principal é democratizar o acesso remoto a obras literárias, académicas e de pesquisa para utilizadores globais, além de oferecer ferramentas avançadas de interação, tais como resumos e geração de questionários através de Inteligência Artificial.

### 👥 Integrantes do Grupo
* **Luigi Arakaki Giarola** — RA: 10771372
* **Enzo Gregorio Fiaschi** — RA: 10770107
* **Misael Abdias Nina Quispe** — RA: 10771398
* **André Elias Lemos Caputo** — RA: 10414551
* **** — RA: 

---

## 🗺️ Diagrama de Casos de Uso (Geral)

Abaixo é apresentado o diagrama geral de casos de uso do sistema, mapeando as interações entre os atores **Leitor** e **Bibliotecário** com os respetivos módulos da plataforma.

<img width="740" height="718" alt="Diagrama de Casos de Uso - Biblioteca Virtual" src="https://github.com/user-attachments/assets/5912603d-3a37-4a3d-867c-b15a55e624a0" />

---

## 📝 Especificações dos Casos de Uso
### Especificação de caso de uso (Luigi Arakaki Giarola; 10771372)

| | |
| :--- | :--- |
| **Identificador** | UC01 |
| **Nome** | Realizar leitura |
| **Atores** | Leitor |
| **Sumário** | O sistema deve permitir que um leitor acesse e leia o conteúdo digital de uma obra disponibilizada na biblioteca. |
| **Pré-condição** | O bibliotecário deve ter pesquisado e selecionado uma obra (através do caso de uso "Consultar obras"). |
| **Pós-condição** | O conteúdo da obra é apresentado ao leitor na tela para visualização e interação. |

---

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O Leitor clica no botão "Ler Obra" na página de detalhes da obra consultada. | |
| | 2. O sistema verifica a disponibilidade do arquivo digital da obra selecionada. |
| | 3. O sistema abre o visualizador de leitura e apresenta a primeira página da obra (ou a última página onde o leitor parou). |
| 4. O Leitor interage com a interface (clica para avançar ou recuar as páginas). | |
| | 5. O sistema atualiza o visualizador com a página correspondente solicitada. |
| 6. O Leitor clica no botão para "Sair" ou "Fechar" a leitura. | |
| | 7. O sistema encerra o visualizador de leitura e retorna à tela de consulta. O caso de uso é encerrado. |

---

### Fluxo Alternativo: A opção selecionada é "Adicionar comentários"

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O Leitor, com a obra aberta no visualizador, clica na opção "Adicionar comentário". | |
| | 2. O sistema abre uma janela solicitando ao Leitor que insira o seu comentário. |
| 3. O Leitor escreve o texto desejado e pressiona o botão "Submeter comentário". | |
| | 4. O sistema registra o comentário no banco de dados, associando-o à obra. |
| | 5. O sistema volta ao passo 4 do fluxo principal (mantendo o leitor no visualizador para continuar a leitura). |


***
***
***


### Especificação de caso de uso (Enzo Gregorio Fiaschi; 10770107)

| | |
| :--- | :--- |
| *Identificador* | UC02 |
| *Nome* | Excluir Obras |
| *Atores* | Bibliotecário |
| *Sumário* | O sistema deve permitir que um bibliotecário consiga excluir uma obra do sistema. |
| *Pré-condição* | O Leitor deve ter pesquisado e selecionado uma obra (através do caso de uso "Consultar obras"). |
| *Pós-condição* | A obra selecionada deve ser excluída. |

---

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O Leitor clica no botão "Ler Obra" na página de detalhes da obra consultada. | |
| | 2. O sistema verifica a disponibilidade do arquivo digital da obra selecionada. |
| | 3. O sistema abre o visualizador de leitura e apresenta a primeira página da obra (ou a última página onde o leitor parou). |
| 4. O bibliotecário interage com a interface (clica no botão de excluir obra). | |
| | 5. O sistema atualiza o visualizador com a página sem a obra escolhida para ser excluída |
| | 6. O sistema encerra o visualizador de consulta e retorna à tela inicial. O caso de uso é encerrado. |

---

### Fluxo exceção 

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O bibliotecário, com a obra aberta no visualizador, clica na opção "excluir obra". | |
| | 2. O sistema indica erro ao tentar processar a instrução. |
| 3. O bibliotecário clica em um botão para ser redirecionado a tela inicial. | |
| | 4. O sistema redireciona o bibliotecário a pagina inicial. |


***
***
***


###Especificação de caso de uso (Misael Abdias; 10771398)

| | |
| :--- | :--- |
| **Identificador** | UC03 |
| **Nome** | Incluir Obra |
| **Atores** | Bibliotecário |
| **Sumário** | O sistema deve permitir que o bibliotecário adicione uma ou mais obras disponibilizando para a leitura. |
| **Pré-condição** | O bibliotecário deve estar logado no sistema e colocar as informações da obra no catálogo. |
| **Pós-condição** | A obra fica disponível para a manipulação desejada, tanto para o leitor quanto para o bibliotecário. |

---

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O bibliotecário clica em adicionar obra. | |
| | 2. O sistema vai exigir dados base da obra, nome, data, autor, distribuidora e gênero. |
| | 3. O sistema, após verificar a validade dos dados, vai adicionar o livro a biblioteca. | 

---

### Fluxo Alternativo: Os dados são inválidos

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O bibliotecário utiliza a data tempo a frente do dia atual ou o nome da obra repetida do mesmo autor. | |
| | 2. O sistema impede a utilização dos dados e sugere cancelar a ação ou corrigir os dados. |
| 3. O bibliotecário arruma os dados e conclui a ação ou desiste dela. | |


***
***
***

### Especificação de caso de uso (André Elias; RA: 10414551)

| | |
| :--- | :--- |
| **Identificador** | UC04 |
| **Nome** | Resumir obras com IA |
| **Atores** | Leitor |
| **Sumário** | O sistema deve permitir que o leitor, com um livro escolhido, possa gerar um resumo com uma IA integrada ao sistema. |
| **Pré-condição** | O Leitor deve ter pesquisado e selecionado uma obra (através do caso de uso "Consultar obras"). |
| **Pós-condição** | O resumo do conteúdo da obra é apresentado ao leitor na tela para visualização e interação. |

---

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O Leitor clica no botão "Resumir com IA" na página de interações da obra consultada. | |
| | 2. O sistema transfere o conteúdo da obra para a IA e pede-a para resumir. |
| | 3. O sistema retorna para o usuário a resposta da IA. |

---

### Fluxo Alternativo: 

### Fluxo de Exceção: A IA está indisponível no momento.

| Ações do Ator | Ações do Sistema |
| :--- | :--- |
| 1. O Leitor clica no botão "Resumir com IA" na página de interações da obra consultada. | |
| | 2. O sistema transfere o conteúdo da obra para a IA e pede-a para resumir. |
| | 3. O sistema indica erro ao tentar processar a instrução. |