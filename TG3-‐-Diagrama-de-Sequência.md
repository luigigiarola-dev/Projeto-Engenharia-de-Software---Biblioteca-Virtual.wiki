# Diagrama de Sequência - UC01: Realizar leitura
### (Luigi Arakaki Giarola; 10771372)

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
### (Enzo Gregorio Fiaschi; 10770107)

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

# Diagrama de Sequência - UC03: Incluir Obra
### (Misael Abdias; 10771398)

## 1. Descrição

Este diagrama mostra a troca de mensagens entre o Bibliotecário e a tela do sistema durante o caso de uso **UC03 - Incluir Obra**, no qual o bibliotecário adiciona uma obra ao acervo informando os dados exigidos.

## 2. Diagrama

<img width="338" height="403" alt="UC03_Incluir_Obra" src="https://github.com/user-attachments/assets/b36913c7-c98d-4acf-b3c4-b6a5df0230fb" />

## 3. Participantes

| Participante | Papel |
| :--- | :--- |
| **bibliotecário** | Ator que cadastra a nova obra no acervo. |
| **:telaChamado** | Tela com a qual o bibliotecário interage para adicionar a obra e preencher seus dados. |

## 4. Mensagens

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 1 | `adicionarObra` | O Bibliotecário clica em "Adicionar obra". |
| 2 | `exigirDados` | O sistema solicita os dados base da obra (nome, data, autor, distribuidora e gênero). |
| 3 | `preencherDados` | O Bibliotecário informa os dados da obra. |
| 4 | `finalizado` | O sistema valida os dados e confirma a inclusão da obra no acervo. |

## 5. Observações

- O diagrama representa o **fluxo principal** do UC03.
- O fluxo alternativo "Os dados são inválidos" (data futura ou obra repetida do mesmo autor) não está representado neste diagrama.

# Diagrama de Sequência - UC04: Resumir obras com IA
### (André Elias; RA: 10414551)

## 1. Descrição

Este diagrama mostra a troca de mensagens entre o Leitor, o Sistema e o Serviço de IA durante o caso de uso **UC04 - Resumir obras com IA**, no qual o leitor gera o resumo de uma obra previamente selecionada.

## 2. Diagrama

<img width="632" height="492" alt="UC04_Consultar_Obra" src="https://github.com/user-attachments/assets/d49ad323-cb24-4279-9873-d0bacb4ebcb0" />

## 3. Pré-condição

A obra deve ter sido previamente pesquisada e selecionada pelo Leitor por meio do caso de uso **"Consultar obras"**.

## 4. Participantes

| Participante | Papel |
| :--- | :--- |
| **Leitor** | Ator que solicita o resumo da obra. |
| **Sistema** | Recebe o pedido, envia o conteúdo da obra para a IA e apresenta o resultado. |
| **Serviço de IA** | Serviço de inteligência artificial integrado ao sistema, responsável por gerar o resumo. |

## 5. Mensagens

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 1 | Clica no botão "Resumir com IA" | O Leitor aciona a geração do resumo na página de interações da obra. |
| 2 | Transfere o texto da obra e solicita um resumo | O Sistema envia o conteúdo da obra ao Serviço de IA. |
| 3 | Retorna o resumo | O Serviço de IA devolve o resumo gerado ao Sistema. |
| 4 | Apresenta o resumo na tela e permite interação | O Sistema exibe o resumo ao Leitor. |

## 6. Observações

- O diagrama representa o **fluxo principal** do UC04.
- O fluxo de exceção "A IA está indisponível no momento" não está representado neste diagrama.


# Diagrama de Sequência - UC05: Consultar obras
### (Murillo Comin; RA: 10755739)

## 1. Descrição
Este diagrama mostra a troca de mensagens entre o Leitor, o Bibliotecário e os objetos do sistema durante o caso de uso UC05 — Consultar obras, incluindo os fluxos alternativos "Nenhuma obra encontrada" e "Aplicar filtros".

##2. Diagrama

<img width="672" height="1103" alt="UC-04 branco" src="https://github.com/user-attachments/assets/dbe29d34-6693-499d-8d93-5b88ef6e4c51" />

## 3. Participantes

| Participante | Papel |
| :--- | :--- |
| **: Leitor** | Ator que pesquisa e consulta as obras. |
| **:Bibliotecário** | Ator que também pode pesquisar e consultar obras. |
| **:telaConsultaObras** | Tela responsável por receber os critérios e apresentar os resultados. |
| **:Obra** | Entidade responsável por fornecer as obras cadastradas e seus detalhes. |

## 4. Mensagens

### Fluxo principal

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 1 | `consultarObras()` | O ator acessa a consulta de obras. |
| 2 | `informarCriterioBusca(criterio)` | Informa título, autor, gênero ou palavra-chave. |
| 3 | `pesquisarObras(criterio)` | A tela solicita a pesquisa das obras. |
| 4 | `abrirVisualizador(obra)` | A tela abre o visualizador de leitura. |
| 5 | `resultadosBusca` | A entidade retorna as obras encontradas. |
| 6 | `exibirListaObras()` | O sistema apresenta a lista de obras. |
| 7 | `selecionarObra()` | O ator escolhe uma obra. |
| 8 | `consultarDetalhes()` | O sistema solicita os detalhes da obra. |
| 9 | `detalhesObra` | A entidade retorna os detalhes. |
| 10 | `exibirDetalhesObra()` | O sistema apresenta a página de detalhes |

### Fluxo alternativo: Nenhuma obra encontrada

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 11 | `mensagemSemResultados` | O sistema informa que nenhuma obra foi encontrada. |
| 12 | `informarNovoCriterio()` | O ator informa um novo critério de busca. |

### Fluxo alternativo: Aplicar Filtros

| Nº | Mensagem | Descrição |
| :--- | :--- | :--- |
| 13 | `aplicarFiltros()` | O ator seleciona filtros adicionais. |
| 14 | `filtrarObras(criterios)` | O sistema aplica os filtros selecionados. |
| 15 | `resultadosFiltrados` | A entidade retorna os resultados filtrados. |
| 16 | `exibirListaAtualizada()` | O sistema apresenta a lista atualizada. |

## 5. Fragmentos

- **loop:** enquanto nenhuma obra for encontrada, o ator pode informar novos critérios de busca.
- **opt:** a aplicação de filtros acontece somente se o ator escolher essa opção.
