**Especificação de Requisitos de Software**
 
*Sistema: Biblioteca Virtual Disciplina: Engenharia de Software*
 
**Histórico de Revisões**
 
| **Versão**          | **Data**   | **Descrição**                                                                                                                  | **Autor(es)**                                                          |
|---------------------|------------|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| Minuta da concepção | 01/01/2026 | Primeira minuta. A ser refinada, principalmente durante o levantamento de requisitos com o cliente.                            | Gustavo                                                                |
| 1.0 (TG1)           | 15/09/2026 | Levantamento inicial de requisitos, diagrama geral de casos de uso e especificações completas (UC01 a UC05).                   | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| 2.0 (TG2)           | 28/10/2026 | Elaboração do Modelo de Domínio / Negócio no Draw.io, definição de 12 entidades, atributos, relacionamentos e multiplicidades. | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| 3.0 (TG3)           | 30/10/2026 | Construção dos Diagramas de Sequência para todos os casos de uso do sistema, participantes, mensagens e fragmentos combinados. | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| 4.0 (Final)         | 12/11/2026 | Consolidação e fechamento da Especificação de Requisitos de Software estruturada segundo a norma IEEE 830.                     | Equipe de Engenharia de Software                                       |
 
**1. Introdução**
 
**1.1 Propósito e escopo do produto**
 
> *“Descrever o propósito do produto de software que está sendo especificado e seu escopo. Podem ser descritos seus benefícios e objetivos. Identificar como o sistema pode ajudar nas estratégias da empresa que fará seu uso.”*
 
O presente documento tem por finalidade especificar de maneira detalhada e formal os requisitos de software para o desenvolvimento da plataforma Biblioteca Virtual. Este documento serve como base técnica e contratual para o desenvolvimento, homologação e manutenção do produto.
 
A Biblioteca Virtual tem como propósito nuclear democratizar o acesso remoto a obras literárias, científicas e acadêmicas, eliminando restrições geográficas e promovendo a inclusão educacional e cultural para usuários de diversos perfis. Como diferencial estratégico e tecnológico, a plataforma incorpora módulos nativos de Inteligência Artificial (IA) generativa, permitindo aos leitores a geração instantânea de resumos conceituais e a criação de questionários de fixação de conteúdo para potencializar a retenção do aprendizado.
 
Para a instituição que adota a plataforma, o sistema otimiza a governança e custódia do acervo digital através de um painel ágil para bibliotecários, permitindo o gerenciamento descentralizado, a preservação do patrimônio intelectual e a obtenção de métricas precisas sobre padrões de leitura e engajamento da comunidade leitora.
 
**2. Descrição Geral**
 
**2.1 Perspectiva do produto**
 
> *“Descrever o contexto e a origem do software. Descrever, por exemplo se o produto faz parte de um pacote de produtos, se é um produto de prateleira, se é um produto personalizado etc.”*
 
A Biblioteca Virtual é um produto de software personalizado (custom software), projetado especificamente para atender às necessidades acadêmicas e operacionais de instituições de ensino e centros de pesquisa. O software foi concebido no âmbito da disciplina de Engenharia de Software.
 
Arquiteturalmente, o sistema adota o paradigma distribuído em nuvem (cloud-native), operando sob o modelo cliente-servidor em camadas lógicas desacopladas: camada de apresentação rica (web/mobile responsive), camada de serviços e regras de negócio baseada em microsserviços/APIs RESTful e camada de persistência composta por banco de dados relacional e repositório de armazenamento de objetos digitais (Object Storage). Adicionalmente, o sistema se comunica externamente com serviços cognitivos de IA via protocolos web seguros.
 
**2.2 Funções do produto**
 
> *“Descrever de forma sucinta as principais funcionalidade do produto.”*
 
As funcionalidades essenciais da Biblioteca Virtual organizam-se nos seguintes macro-módulos:
 
> **• •** Consulta e Descoberta de Obras: Pesquisa multicritério (título, autor, gênero ou palavra-chave) combinada com filtros dinâmicos de ano de publicação, idioma e disponibilidade imediata.
>
> **• •** Leitura e Navegação Digital: Visualizador de leitura web integrado com navegação de páginas (avançar/recuar), persistência contínua da última página acessada (bookmarking automático) e ambiente visual imersivo.
>
> **• •** Interação e Avaliações: Mecanismo para inserção de comentários críticos ou anotações vinculadas à obra, bem como atribuição de avaliações quantitativas (notas).
>
> **• •** Assistência Cognitiva com Inteligência Artificial: Geração automatizada de sínteses conceituais de livros e elaboração dinâmica de questionários de múltipla escolha com gabarito para aferição de compreensão.
>
> **• •** Gestão e Curadoria do Acervo: Módulo administrativo privativo para bibliotecários realizarem o cadastro estruturado de novas obras (com validações estritas de datas e títulos) e a exclusão controlada de registros.
 
**2.3 Usuários e características de uso**
 
> *“Identificar os principais usuários do sistema e seus objetivos durante o seu uso. Para cada tipo de usuário, deixar claro quais suas regras de utilização e possíveis hierarquias.”*
 
O sistema define dois perfis de usuários com privilégios e papéis estritamente diferenciados por controle de acesso baseado em papéis (RBAC):
 
| **Perfil de Usuário** | **Objetivos no Sistema**                                                                                                                                        | **Regras de Utilização e Permissões**                                                                                                                                                                                |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Leitor                | Localizar obras, realizar leituras online, marcar livros como favoritos, postar comentários, avaliar obras e solicitar resumos/testes pedagógicos via IA.       | \- Acesso mediante autenticação prévia (login/senha). - Não possui autorização para criar, alterar ou excluir obras do acervo público. - Pode interagir com seus próprios dados de leitura, notas e resumos gerados. |
| Bibliotecário         | Gerenciar o ciclo de vida do acervo: incluir novas obras, preencher metadados bibliográficos, anexar arquivos digitais e excluir obras obsoletas ou incorretas. | \- Possui privilégios administrativos totais sobre as entidades Obra, Autor, Gênero e Distribuidora. - Mantém também todas as permissões de consulta e leitura atribuídas aos leitores.                              |
 
**2.4 Ambiente Operacional**
 
> *“Descrever o ambiente no qual o software deve funcionar, considerando plataforma de hardware, sistema operacional e versões.”*
 
A aplicação foi projetada para operar de forma transparente nas seguintes configurações de ambiente:
 
> **• Ambiente Cliente:** Dispositivos Clientes: Desktops, notebooks, tablets e smartphones executando navegadores web modernos em conformidade com W3C (Google Chrome versão 110+, Mozilla Firefox 110+, Microsoft Edge 110+, Apple Safari 16+) sobre sistemas Windows 10/11, macOS, Linux, Android e iOS.
>
> **• Ambiente Servidor:** Servidores Linux corporativos (Ubuntu Server 22.04 LTS ou Red Hat Enterprise Linux 9), executando containers Docker orquestrados.
>
> **• Banco de Dados:** PostgreSQL versão 15 ou superior, garantindo integridade transacional ACID e suporte a índices de busca textual.
>
> **• Serviços Cognitivos:** Integração REST com APIs de LLM corporativas (Google Gemini API ou similar) providas via endpoints TLS 1.3.
 
**3. Requisitos de interface externa**
 
**3.1 Interface de usuário**
 
> *“Descrever as características principais da interface do usuário. Essa seção pode incluir imagens de exemplos de telas, layouts e outros elementos gráficos. No entanto, não é necessário muito detalhamento, já que um outro documento deve ser produzido para especificar a interface de usuário.”*
 
A interface de usuário é baseada em princípios modernos de Design System responsivo, priorizando usabilidade, clareza tipográfica e baixo esforço cognitivo:
 
> **• •** Tela de Consulta e Catálogo: Apresenta cabeçalho com barra de busca inteligente em destaque, painel lateral colapsável com filtros refinados (idioma, ano, disponibilidade) e grade central de cards com capas das obras, títulos, autores e avaliações médias.
>
> **• •** Tela de Detalhes da Obra: Exibe imagem ampliada da capa, dados catalográficos completos (sinopse, autor, gênero, editora/distribuidora), seção de comentários da comunidade e botões de ação contextuais ('Ler Obra', 'Resumir com IA', 'Salvar nos Favoritos'). Para o bibliotecário, exibe o botão 'Excluir Obra'.
>
> **• •** Visualizador de Leitura: Ambiente 'distraction-free' com controles discretos de paginação (anterior/próxima), indicador numérico da página atual e progresso percentual, botão de encerramento da sessão e atalho para o modal flutuante de adição de comentários.
>
> **• •** Tela Administrativa de Cadastro (telaChamado): Formulário com validação em tempo real contendo campos textuais, seletores de data e componente de upload para o arquivo digital da obra.
 
**3.2 Interface de hardware**
 
> *“Descrever as características lógicas e físicas das interfaces entre o software e o hardware no qual ele vai operar. Podem ser listados os tipos de dispositivos suportados, a natureza dos dados e como as interações entre eles será gerenciada.”*
 
Do lado cliente, a plataforma interage com dispositivos físicos de entrada padrão, tais como teclado, mouse e superfícies sensíveis ao toque (touchscreens), com suporte a gestos de deslizamento (swipe) em dispositivos móveis para transição de páginas. Suporta monitores com resoluções desde 360x640 pixels (mobile) até 3840x2160 pixels (monitores 4K).
 
Do lado servidor, a infraestrutura física/virtual mínima recomendada compreende instâncias de 4 vCPUs, 8 GB de memória RAM e subsistema de armazenamento SSD de alta taxa de transferência (mínimo de 1000 IOPS) para rápida leitura e streaming de trechos de livros.
 
**3.3 Interface de software**
 
> *“Descreve outros componentes de software que o produto deverá se comunicar, incluindo bancos de dados, ferramentas, bibliotecas, Application Programming Interface (API), entre outros.”*
 
O software estabelece comunicação com os seguintes componentes externos de infraestrutura:
 
> **• SGBD:** Sistema Gerenciador de Banco de Dados Relacional (PostgreSQL): Comunicação via driver nativo e pooling de conexões TCP/IP para operações transacionais nas tabelas de dados.
>
> **• API de IA Generativa:** Serviço de Inteligência Artificial: Comunicação através de endpoints HTTPS RESTful consumindo payloads JSON com o conteúdo da obra para retorno de resumos estruturados e matrizes de questões avaliativas.
>
> **• Storage de Arquivos:** Repositório de Armazenamento de Arquivos: Bucket compatível com S3/Cloud Storage para custódia segura, versionamento e download dos arquivos binários das obras digitais.
 
**3.4 Interface de comunicação**
 
> *“Descrever os requisitos relacionados à comunicação do produto de software proposto com elementos como e-mails, navegadores, protocolos de servidores de rede etc.”*
 
Toda a camada de comunicação segue as melhores práticas de cibersegurança da indústria:
 
> **• Protocolo de Transporte:** Protocolo HTTPS (Hypertext Transfer Protocol Secure) sobre a porta 443, com certificado digital TLS 1.3 ativo e renovação automática, impedindo ataques de interceptação (man-in-the-middle).
>
> **• Formato de Mensagens:** Representação e tráfego de dados padronizados em JSON (RFC 8259), com cabeçalhos HTTP estritos para controle de cache, CORS (Cross-Origin Resource Sharing) e Content-Security-Policy (CSP).
 
**4. Recursos do sistema**
 
> *“Recurso 1 (OBS: aqui deve ser descrito o nome da função) Descrição e prioridade: Descrever, de forma sucinta, a função do sistema e sua prioridade (alta, média, baixa). Podem ser descritos os benefícios, custo, risco e penalidade do recurso. Sequência de Estímulo/Resposta: Descreve a sequência de ações dos usuários e as respostas do sistema. Requisitos funcionais: Descreve em formato de itens ou tabela os requisitos funcionais associados ao recurso que está sendo especificado.”*
 
**Recurso 1: Realizar Leitura e Adicionar Comentários (UC01)**
 
*Responsável pela concepção: Luigi Arakaki Giarola (RA: 10771372)*
 
**Descrição e Prioridade**
 
Função que viabiliza ao leitor a visualização, leitura contínua e estudo de obras digitais disponibilizadas na biblioteca, incluindo a possibilidade de navegar entre páginas, retomar a leitura a partir da última página acessada e registrar comentários contextuais sobre a obra.
 
Prioridade: Alta. Trata-se da funcionalidade primária e razão de ser da plataforma. Benefício crítico: democratização do conhecimento. Penalidade: Altíssima em caso de inoperância, inviabilizando o uso do sistema.
 
**Sequência de Estímulo/Resposta (Fluxo do Caso de Uso)**
 
1\. O Leitor clica no botão 'Ler Obra' na tela de detalhes da obra consultada (:telaDetalhesObra).
 
2\. A tela invoca verificarDisponibilidade() na entidade :Obra.
 
3\. A :Obra confirma que o arquivo digital está íntegro e disponível (arquivoDisponivel).
 
4\. A tela comanda abrirVisualizador(obra) no componente :visualizadorLeitura.
 
5\. O visualizador apresenta a primeira página ou a última página lida (exibirPagina).
 
6\. \[Fragmento loop\]: Enquanto estiver lendo, o Leitor aciona avancarPagina() ou recuarPagina(). O visualizador processa e retorna paginaAtualizada.
 
7\. \[Fragmento opt - Adicionar comentários\]: O Leitor clica em adicionarComentario(); o visualizador exibe janelaComentario; o Leitor preenche e dispara submeterComentario(texto); o visualizador executa registrarComentario(texto, obra) na entidade :Comentario; a entidade confirma comentarioRegistrado; o visualizador exibe confirmacao e o leitor retoma a leitura.
 
8\. O Leitor finaliza a leitura clicando em fecharLeitura(); o visualizador envia retornarTelaConsulta para a tela de detalhes.
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                                                     | **Prioridade** |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------|----------------|
| REQ-01.1          | O sistema deve verificar a disponibilidade física e lógica do arquivo digital da obra antes de inicializar o leitor.           | Alta           |
| REQ-01.2          | O sistema deve armazenar e restaurar automaticamente a última página lida pelo leitor cadastrado.                              | Alta           |
| REQ-01.3          | O visualizador de leitura deve permitir a transição instantânea de páginas (avançar e recuar) via botões e atalhos de teclado. | Alta           |
| REQ-01.4          | O sistema deve disponibilizar formulário modal para inserção de comentários durante a sessão de leitura.                       | Média          |
| REQ-01.5          | O sistema deve registrar o comentário associando-o permanentemente ao Leitor, à Obra e com timestamp de criação.               | Média          |
 
**Recurso 2: Excluir Obras do Acervo (UC02)**
 
*Responsável pela concepção: Enzo Gregorio Fiaschi (RA: 10770107)*
 
**Descrição e Prioridade**
 
Função administrativa que possibilita ao bibliotecário excluir obras obsoletas, duplicadas ou que não possuem mais autorização de distribuição no acervo da biblioteca.
 
Prioridade: Média-Alta. Benefício: Higienização e conformidade jurídica do acervo. Risco: Perda inadvertida de dados catalográficos, mitigada por confirmação explícita em dois passos.
 
**Sequência de Estímulo/Resposta (Fluxo do Caso de Uso)**
 
1\. O Bibliotecário clica na opção 'Excluir Obra' na Interface gerencial.
 
2\. A Interface solicita a tela de seleção ao Sistema.
 
3\. O Sistema obtém os registros e exibe a lista de obras cadastradas.
 
4\. O Bibliotecário seleciona a obra desejada e clica no botão 'Excluir'.
 
5\. A Interface dispara solicita exclusão da obra para o Sistema.
 
6\. O Sistema submete verificação de existência e permissão ao Banco de Dados.
 
7\. \[Fragmento alt - Caminho de Sucesso\]: O Banco de Dados confirma a exclusão; o Sistema retorna sucesso à Interface; a Interface exibe notificação de êxito e atualiza a listagem de obras em tela.
 
8\. \[Fragmento alt - Caminho de Falha\]: O Banco de Dados retorna erro (registro inexistente ou violação de integridade); o Sistema repassa mensagem de erro; a Interface apresenta o alerta de falha e mantém a listagem inalterada.
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                                                       | **Prioridade** |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------|
| REQ-02.1          | O sistema deve restringir o acesso à função de exclusão estritamente a usuários autenticados com papel de Bibliotecário.         | Alta           |
| REQ-02.2          | O sistema deve exibir caixa de diálogo de confirmação ('Tem certeza que deseja excluir esta obra?') antes de disparar o comando. | Alta           |
| REQ-02.3          | O sistema deve remover o registro da obra do catálogo e revogar o acesso aos seus arquivos digitais.                             | Alta           |
| REQ-02.4          | O sistema deve retornar mensagem de erro amigável caso a obra não possa ser excluída por dependências de sistema.                | Média          |
 
**Recurso 3: Incluir Obra no Acervo (UC03)**
 
*Responsável pela concepção: Misael Abdias Nina Quispe (RA: 10771398)*
 
**Descrição e Prioridade**
 
Função que permite a inclusão de novas obras literárias e científicas no catálogo geral da biblioteca virtual mediante cadastro de metadados obrigatórios e anexo do arquivo de leitura.
 
Prioridade: Alta. Benefício: Expansão constante do acervo. Risco: Inserção de dados errôneos ou datas futuras, controlado por validação de esquema.
 
**Sequência de Estímulo/Resposta (Fluxo do Caso de Uso)**
 
1\. O Bibliotecário clica no botão 'Adicionar obra' na interface administrativa.
 
2\. A tela (:telaChamado) apresenta os campos obrigatórios exigindo: título/nome, data de publicação, autor, distribuidora e gênero literário.
 
3\. O Bibliotecário preenche todos os dados e seleciona o arquivo digital correspondente.
 
4\. O sistema valida as informações inseridas (impedindo datas futuras e obras com mesmo título para o mesmo autor).
 
5\. O sistema confirma a persistência da obra e apresenta a mensagem de cadastro finalizado com sucesso.
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                                                          | **Prioridade** |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|----------------|
| REQ-03.1          | O sistema deve fornecer interface de cadastro exigindo: Título, Data de Publicação, Autor, Distribuidora, Gênero e Arquivo Digital. | Alta           |
| REQ-03.2          | O sistema deve validar que a Data de Publicação não ultrapasse a data corrente do sistema.                                          | Alta           |
| REQ-03.3          | O sistema deve impedir o cadastro em duplicidade de obras com o mesmo título vinculadas ao mesmo autor.                             | Alta           |
| REQ-03.4          | O sistema deve disponibilizar a nova obra para busca e leitura imediatamente após a finalização do cadastro.                        | Alta           |
 
**Recurso 4: Resumir Obras com Inteligência Artificial (UC04)**
 
*Responsável pela concepção: André Elias Lemos Caputo (RA: 10414551)*
 
**Descrição e Prioridade**
 
Recurso inteligente que processa o conteúdo integral ou parcial da obra e gera automaticamente uma síntese concisa e coesa através de serviços integrados de Inteligência Artificial.
 
Prioridade: Média. Benefício: Facilidade de consulta e apoio pedagógico aos leitores. Pré-condição: A obra deve ter sido previamente selecionada através da consulta de acervo.
 
**Sequência de Estímulo/Resposta (Fluxo do Caso de Uso)**
 
1\. O Leitor, localizado na página de detalhes da obra, clica no botão 'Resumir com IA'.
 
2\. O Sistema extrai o texto base da obra e transfere os dados ao Serviço de IA solicitando a síntese.
 
3\. O Serviço de IA processa o texto e devolve o resumo gerado ao Sistema.
 
4\. O Sistema formata e exibe o resumo na tela do leitor, viabilizando leitura e interação.
 
5\. \[Fluxo de Exceção\]: Caso o serviço de IA esteja instável ou ocorra timeout de rede, o sistema exibe notificação amigável de erro informando a indisponibilidade momentânea.
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                                       | **Prioridade** |
|-------------------|------------------------------------------------------------------------------------------------------------------|----------------|
| REQ-04.1          | O sistema deve disponibilizar a opção 'Resumir com IA' para usuários autenticados na página de detalhes da obra. | Média          |
| REQ-04.2          | O sistema deve se comunicar de forma assíncrona com o serviço de IA, exibindo indicador de carregamento na tela. | Média          |
| REQ-04.3          | O sistema deve salvar em banco de dados o resumo gerado (entidade ResumoIA) com data de geração.                 | Baixa          |
| REQ-04.4          | O sistema deve conter mecanismo de timeout de no máximo 30 segundos com fallback e tratamento de falha.          | Alta           |
 
**Recurso 5: Consultar Obras no Acervo (UC05)**
 
*Responsável pela concepção: Murillo Comin da Silva (RA: 10755739)*
 
**Descrição e Prioridade**
 
Mecanismo central de pesquisa e navegação do acervo, permitindo localização por termos textuais e aplicação de filtros avançados por leitores e bibliotecários.
 
Prioridade: Alta. Funcionalidade pré-requisito para todos os demais casos de uso do sistema.
 
**Sequência de Estímulo/Resposta (Fluxo do Caso de Uso)**
 
1\. O ator (Leitor ou Bibliotecário) acessa a tela de consulta (:telaConsultaObras) e aciona consultarObras().
 
2\. O ator informa o critério de busca desejado via informarCriterioBusca(criterio).
 
3\. A tela requisita pesquisarObras(criterio) à entidade :Obra.
 
4\. A entidade :Obra retorna a lista de resultadosBusca.
 
5\. A tela renderiza os resultados através de exibirListaObras().
 
6\. O ator seleciona uma das obras exibidas (selecionarObra()).
 
7\. O sistema solicita consultarDetalhes() à :Obra, recebe detalhesObra e renderiza exibirDetalhesObra().
 
8\. \[Fragmento loop - Nenhuma obra encontrada\]: Caso nenhum registro seja localizado, a tela emite mensagemSemResultados e o ator pode digitar informarNovoCriterio() repetidas vezes.
 
9\. \[Fragmento opt - Aplicar Filtros\]: O ator clica em aplicarFiltros(), o sistema comanda filtrarObras(criterios), a :Obra devolve resultadosFiltrados e a tela apresenta exibirListaAtualizada().
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                                   | **Prioridade** |
|-------------------|--------------------------------------------------------------------------------------------------------------|----------------|
| REQ-05.1          | O sistema deve permitir pesquisa textual indexada por título, autor, gênero ou palavras-chave.               | Alta           |
| REQ-05.2          | O sistema deve exibir resultados com miniatura de capa, título, autor e indicador de disponibilidade.        | Alta           |
| REQ-05.3          | O sistema deve fornecer filtros refinados por idioma, ano de publicação e disponibilidade física/digital.    | Alta           |
| REQ-05.4          | O sistema deve apresentar página detalhada com sinopse, metadados catalográficos e avaliações da obra.       | Alta           |
| REQ-05.5          | O sistema deve exibir mensagem instrutiva quando a consulta não retornar resultados, sugerindo novos termos. | Média          |
 
**Recurso 6: Geração de Questionários com IA e Favoritos (TG2)**
 
*Mapeado a partir do Modelo de Domínio / Negócio (TG2)*
 
**Descrição e Prioridade**
 
Permite ao leitor salvar obras em sua estante particular de leitura e gerar questionários de múltipla escolha com gabarito avaliativo através do motor de IA.
 
Prioridade: Média-Baixa. Benefício: Fixação de conhecimento pedagógico e comodidade ao usuário.
 
**Requisitos Funcionais**
 
| **Identificador** | **Descrição do Requisito**                                                                               | **Prioridade** |
|-------------------|----------------------------------------------------------------------------------------------------------|----------------|
| REQ-06.1          | O sistema deve viabilizar a geração de questionários avaliativos sobre a obra selecionada através de IA. | Média          |
| REQ-06.2          | Cada questionário deve ser armazenado como uma composição com enunciado, alternativas e gabarito.        | Média          |
| REQ-06.3          | O leitor deve poder favoritar e desmarcar obras em sua lista pessoal de leitura ('Salvar Livros').       | Média          |
| REQ-06.4          | O leitor deve poder atribuir notas de avaliação (1 a 5 estrelas) acompanhadas de data e hora.            | Média          |
 
**5. Requisitos não-funcionais**
 
> *“Descrever os requisitos não-funcionais do sistema. Existe uma especificação diferentes para esses requisitos (que ajudam a definir a arquitetura do sistema). No entanto, aqui podem ser listados de forma sucinta. Requisitos não-funcionais, geralmente, são relacionados com desempenho, segurança, usabilidade, confiabilidade e suporte.”*
 
Os requisitos não-funcionais delimitam critérios de qualidade, confiabilidade arquitetural e restrições técnicas da plataforma:
 
| **Identificador** | **Categoria**  | **Descrição do Requisito Não-Funcional**                                                                                                    |
|-------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| RNF-01            | Desempenho     | O tempo de resposta para qualquer busca no acervo deve ser inferior a 2,0 segundos sob carga normal.                                        |
| RNF-02            | Desempenho     | A paginação no visualizador de leitura (troca de página) deve responder visualmente em menos de 1,0 segundo.                                |
| RNF-03            | Segurança      | Todas as senhas de usuários devem ser armazenadas com algoritmos de hashing com salt (BCrypt ou Argon2).                                    |
| RNF-04            | Segurança      | O sistema deve adotar controle estrito de privilégios (RBAC): apenas bibliotecários podem executar rotinas de inclusão e exclusão de obras. |
| RNF-05            | Usabilidade    | A interface gráfica deve ser responsiva e intuitiva, aderindo às diretrizes de acessibilidade WCAG 2.1 nível AA.                            |
| RNF-06            | Confiabilidade | A plataforma deve manter disponibilidade mínima de 99,5% do tempo de operação mensal, com isolamento de falhas para a API de IA.            |
| RNF-07            | Suporte        | O sistema deve registrar logs auditáveis de todas as operações administrativas (inclusão, alteração e exclusão de obras).                   |
 
**6. Modelos de análise**
 
> *“Descrever os modelos de análise que foram elaborados durante todo o processo de engenharia de requisitos e apresentar os diagramas construídos (diagrama de caso de uso, diagrama de classe, diagrama de sequência, entre outros).”*
 
Durante o processo de levantamento e detalhamento de requisitos (etapas TG1, TG2 e TG3 da disciplina de Engenharia de Software), foram desenvolvidos os seguintes modelos de análise fundamentais:
 
**6.1 Modelo de Casos de Uso (TG1)**
 
O Diagrama de Casos de Uso Geral consolida os fluxos de valor entregues aos atores Leitor e Bibliotecário:
 
> **• Ator Leitor:** Leitor: Ator consumidor que interage com as funcionalidades 'UC05: Consultar obras', 'UC01: Realizar leitura' (estendida por 'Adicionar comentários'), 'UC04: Resumir obras com IA', 'Gerar questionários com IA', 'Salvar livros' e 'Avaliar obras'.
>
> **• Ator Bibliotecário:** Bibliotecário: Ator gestor com direitos administrativos que interage com 'UC05: Consultar obras', 'UC02: Excluir obras' e 'UC03: Incluir obra'.
>
> **• Relacionamentos:** Relações de Extensão: O caso de uso 'Adicionar comentários' opera como um fluxo alternativo/extensão direta da experiência de leitura em 'UC01: Realizar leitura'.
 
**6.2 Modelo de Domínio / Negócio (TG2)**
 
O Modelo de Domínio foi modelado na ferramenta Draw.io, definindo as 12 entidades fundamentais, seus atributos representativos e suas multiplicidades:
 
| **Entidade**      | **Descrição de Negócio**                                              | **Atributos Principais**                                                     |
|-------------------|-----------------------------------------------------------------------|------------------------------------------------------------------------------|
| Obra              | Livro ou material intelectual disponibilizado no acervo digital.      | id, titulo, dataPublicacao, sinopse, idioma, disponibilidade, arquivoDigital |
| Autor             | Pessoa física ou jurídica responsável pela criação da obra.           | id, nome                                                                     |
| Gênero            | Categoria literária ou temática que classifica a obra.                | id, nome                                                                     |
| Distribuidora     | Empresa responsável pela publicação ou distribuição da obra.          | id, nome                                                                     |
| Leitor            | Usuário consumidor que pesquisa, lê e interage com o acervo.          | id, nome, email, senha                                                       |
| Bibliotecário     | Usuário gestor com privilégios para catalogar e manter o catálogo.    | id, nome, email, senha                                                       |
| Comentário        | Texto opinativo ou de análise crítica registrado sobre uma obra.      | id, texto, dataHora                                                          |
| Avaliação         | Nota quantitativa (rating) atribuída pelo leitor a uma obra.          | id, nota, dataHora                                                           |
| Leitura           | Registro do progresso do leitor para retomada contínua de onde parou. | ultimaPagina, dataUltimaLeitura                                              |
| Resumo (IA)       | Síntese automática do conteúdo da obra gerada por IA.                 | id, conteudo, dataGeracao                                                    |
| Questionário (IA) | Conjunto de perguntas para teste e fixação de conteúdo.               | id, dataGeracao                                                              |
| Questão           | Pergunta individual com enunciado, alternativas e gabarito.           | enunciado, alternativas, respostaCorreta                                     |
 
**Relacionamentos de Negócio:** Matriz de Relacionamentos e Multiplicidades:
 
> **• Catalogação:** Autor (1) escreve (\*) Obra \| Gênero (1) classifica (\*) Obra \| Distribuidora (1) distribui (\*) Obra.
>
> **• Governança:** Bibliotecário (1) cadastra (\*) Obra \| Leitor (\*) salva (\*) Obra.
>
> **• Interação Social:** Leitor (1) escreve (\*) Comentário e Obra (1) recebe (\*) Comentário \| Leitor (1) faz (\*) Avaliação e Obra (1) recebe (\*) Avaliação.
>
> **• Histórico de Leitura:** Leitor (1) realiza (\*) Leitura e Obra (1) registra (\*) Leitura (associação que preserva a última página lida).
>
> **• Serviços Cognitivos:** Leitor (1) solicita (\*) Resumo e Obra (1) possui (\*) Resumo \| Leitor (1) solicita (\*) Questionário e Obra (1) possui (\*) Questionário.
>
> **• Composição Forte:** Questionário (1) contém (1..\*) Questão — Relação estrita de Composição: as questões não têm ciclo de vida independente e deixam de existir se o questionário for removido.
 
**6.3 Diagramas de Sequência (TG3)**
 
Os Diagramas de Sequência modelam o comportamento dinâmico e temporal das mensagens entre atores, fronteiras de interface, controladores e entidades do banco de dados:
 
> **• • UC01:** UC01 (Realizar leitura): Envolve :Leitor, :telaDetalhesObra, :visualizadorLeitura, :Obra e :Comentario. Contém fragmento loop (passos 6-7) para paginação e fragmento opt (passos 8-13) para envio e registro de comentários.
>
> **• • UC02:** UC02 (Excluir Obras): Envolve Bibliotecário, Interface, Sistema e Banco de Dados. Contém fragmento alt cobrindo o fluxo de exclusão bem-sucedida (passos 7-9) versus erro/recusa de exclusão (passos 7'-9').
>
> **• • UC03:** UC03 (Incluir Obra): Envolve bibliotecário e :telaChamado em diálogo direto de entrada de dados (passos 1-4) com validações de unicidade e data cronológica.
>
> **• • UC04:** UC04 (Resumir obras com IA): Envolve Leitor, Sistema e Serviço de IA mediando a transferência segura do texto da obra e a recepção do resumo sintetizado (passos 1-4).
>
> **• • UC05:** UC05 (Consultar obras): Envolve :Leitor, :Bibliotecário, :telaConsultaObras e :Obra. Contém fragmento loop (passos 11-12) para repetição de buscas vazias e fragmento opt (passos 13-16) para refinamento através de múltiplos filtros.
 