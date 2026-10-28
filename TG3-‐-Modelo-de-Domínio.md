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