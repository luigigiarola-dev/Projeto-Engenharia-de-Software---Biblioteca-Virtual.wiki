# Diagrama de Sequência - UC01: Realizar leitura

## 1. Descrição

Este diagrama mostra a troca de mensagens entre o Leitor e os objetos do sistema durante o caso de uso **UC01 - Realizar leitura**, incluindo o fluxo alternativo "Adicionar comentários".

## 2. Diagrama

<img width="1101" height="893" alt="Diagrama de Sequência - UC01 Realizar leitura" src="https://github.com/user-attachments/assets/3fb03362-4e9d-4897-a702-3842416e1007" />

## 3. Participantes

| Participante | Papel |
| :--- | :--- |
| **: Leitor** | Ator que lê a obra. |
| **:telaDetalhesObra** | Tela com os detalhes da obra consultada, onde fica o botão "Ler Obra". |
| **:visualizadorLeitura** | Tela de leitura, com a navegação entre páginas e o comentário. |
| **:Obra** | Entidade que guarda o arquivo digital e a disponibilidade. |
| **:Comentario** | Entidade que guarda o comentário do leitor. |

## 4. Mensagens

### Fluxo principal

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 1 | `lerObra()` | O Leitor clica em "Ler Obra". |
| 2 | `verificarDisponibilidade()` | A tela consulta a Obra. |
| 3 | `arquivoDisponivel` | A Obra confirma que o arquivo digital está disponível. |
| 4 | `abrirVisualizador(obra)` | A tela abre o visualizador de leitura. |
| 5 | `exibirPagina` | O visualizador mostra a primeira página, ou a última lida. |
| 6 | `avancarPagina()` / `recuarPagina()` | O Leitor navega entre as páginas. |
| 7 | `paginaAtualizada` | O visualizador exibe a página solicitada. |
| 14 | `fecharLeitura()` | O Leitor encerra a leitura. |
| 15 | `retornarTelaConsulta` | O sistema volta à tela de consulta. |

### Fluxo alternativo: Adicionar comentários

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 8 | `adicionarComentario()` | O Leitor escolhe a opção de comentar. |
| 9 | `janelaComentario` | O sistema abre a janela para o texto. |
| 10 | `submeterComentario(texto)` | O Leitor envia o comentário. |
| 11 | `registrarComentario(texto, obra)` | O visualizador cria o Comentário associado à obra. |
| 12 | `comentarioRegistrado` | O Comentário confirma o registro. |
| 13 | `confirmacao` | O sistema confirma e o leitor continua a leitura (volta ao passo 6). |

## 5. Fragmentos

- **loop:** enquanto o leitor estiver lendo, ele pode navegar entre as páginas (passos 6 e 7).
- **opt:** o comentário só acontece se o Leitor escolher "Adicionar comentário".



# Diagrama de Sequência - UC02: Excluir Obras

## 1. Descrição

Este diagrama mostra a troca de mensagens entre o Bibliotecário e os componentes do sistema durante o caso de uso **UC02 - Excluir Obras**, incluindo o fluxo alternativo em que a obra não é encontrada ou não pode ser excluída.

## 2. Diagrama

<img width="1195" height="1006" alt="UC02_Excluir_Obras drawio" src="https://github.com/user-attachments/assets/1d7ab87b-6c48-4522-a17a-83f77eecf855" />

## 3. Participantes

| Participante | Papel |
| :--- | :--- |
| **Bibliotecário** | Ator responsável por excluir obras do acervo. |
| **Interface** | Tela com a qual o Bibliotecário interage (botão "Excluir Obra" e lista de obras). |
| **Sistema** | Componente que processa a solicitação de exclusão. |
| **Banco de Dados** | Armazena as obras e confirma a existência, a permissão e a exclusão. |

## 4. Mensagens

### Seleção da obra

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 1 | Clica em "Excluir Obra" | O Bibliotecário aciona a opção de exclusão. |
| 2 | Solicita tela de seleção | A Interface pede ao Sistema a lista de obras. |
| 3 | Exibe lista de obras | O Sistema retorna as obras para a Interface. |
| 4 | Seleciona obra e clica "Excluir" | O Bibliotecário escolhe a obra e confirma a exclusão. |

### Processamento da exclusão

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 5 | Solicita exclusão da obra | A Interface envia o pedido ao Sistema. |
| 6 | Verifica existência e permissão | O Sistema consulta o Banco de Dados. |

### Fluxo alternativo `alt`

**[Obra encontrada e exclusão bem-sucedida]**

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 7 | Confirma exclusão | O Banco de Dados confirma que a obra foi excluída. |
| 8 | Retorna sucesso | O Sistema informa a Interface. |
| 9 | Exibe sucesso e atualiza lista | A Interface mostra o resultado ao Bibliotecário, com a lista atualizada. |

**[Obra não encontrada ou não pode ser excluída]**

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 7' | Retorna erro | O Banco de Dados informa que a exclusão não foi possível. |
| 8' | Retorna mensagem de erro | O Sistema repassa o erro para a Interface. |
| 9' | Exibe erro e mantém lista | A Interface mostra o erro e mantém a lista como estava. |

## 5. Fragmentos

- **alt:** representa os dois caminhos possíveis após a verificação (passo 6). Ou a obra é encontrada e excluída (passos 7 a 9), ou ocorre um erro e a obra permanece no acervo (passos 7' a 9').