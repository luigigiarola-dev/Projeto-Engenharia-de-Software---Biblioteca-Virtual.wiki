# Especificação de Requisitos de Software
**Sistema:** Biblioteca Virtual  
**Disciplina:** Engenharia de Software  
---
## Histórico de Revisões
| Versão | Data | Descrição | Autor(es) |
| :--- | :--- | :--- | :--- |
| **Minuta da concepção** | 01/01/2026 | Primeira minuta. A ser refinada, principalmente durante o levantamento de requisitos com o cliente. | Gustavo |
| **1.0 (TG1)** | 15/09/2026 | Levantamento inicial de requisitos, diagrama geral de casos de uso e especificações completas (UC01 a UC05). | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| **2.0 (TG2)** | 28/10/2026 | Elaboração do Modelo de Domínio / Negócio no Draw.io, definição de 12 entidades, atributos, relacionamentos e multiplicidades. | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| **3.0 (TG3)** | 30/10/2026 | Construção dos Diagramas de Sequência para todos os casos de uso do sistema, participantes, mensagens e fragmentos combinados. | Luigi Arakaki, Enzo Fiaschi, Misael Abdias, André Elias, Murillo Comin |
| **4.0 (Final)** | 12/11/2026 | Consolidação e fechamento da Especificação de Requisitos de Software estruturada segundo a norma IEEE 830. | Equipe de Engenharia de Software |
---
## 1. Introdução
### 1.1 Propósito e escopo do produto
> *“Descrever o propósito do produto de software que está sendo especificado e seu escopo. Podem ser descritos seus benefícios e objetivos. Identificar como o sistema pode ajudar nas estratégias da empresa que fará seu uso.”*
O presente documento tem por finalidade especificar de maneira detalhada e formal os requisitos de software para o desenvolvimento da plataforma **Biblioteca Virtual**. Este documento serve como base técnica e contratual para o desenvolvimento, homologação e manutenção do produto.
A **Biblioteca Virtual** tem como propósito nuclear democratizar o acesso remoto a obras literárias, científicas e acadêmicas, eliminando restrições geográficas e promovendo a inclusão educacional e cultural para usuários de diversos perfis. Como diferencial estratégico e tecnológico, a plataforma incorpora módulos nativos de **Inteligência Artificial (IA)** generativa, permitindo aos leitores a geração instantânea de resumos conceituais e a criação de questionários de fixação de conteúdo para potencializar a retenção do aprendizado.
Para a instituição que adota a plataforma, o sistema otimiza a governança e custódia do acervo digital através de um painel ágil para bibliotecários, permitindo o gerenciamento descentralizado, a preservação do patrimônio intelectual e a obtenção de métricas precisas sobre padrões de leitura e engajamento da comunidade leitora.
---
## 2. Descrição Geral
### 2.1 Perspectiva do produto
> *“Descrever o contexto e a origem do software. Descrever, por exemplo se o produto faz parte de um pacote de produtos, se é um produto de prateleira, se é um produto personalizado etc.”*
A **Biblioteca Virtual** é um produto de software personalizado (*custom software*), projetado especificamente para atender às necessidades acadêmicas e operacionais de instituições de ensino e centros de pesquisa. O software foi concebido no âmbito da disciplina de Engenharia de Software.
Arquiteturalmente, o sistema adota o paradigma distribuído em nuvem (*cloud-native*), operando sob o modelo cliente-servidor em camadas lógicas desacopladas: camada de apresentação rica (web/mobile responsive), camada de serviços e regras de negócio baseada em microsserviços/APIs RESTful e camada de persistência composta por banco de dados relacional e repositório de armazenamento de objetos digitais (Object Storage). Adicionalmente, o sistema se comunica externamente com serviços cognitivos de IA via protocolos web seguros.
```mermaid
flowchart LR
    subgraph Apresentacao["Camada de Apresentação (Frontend)"]
        UI["Navegador Web / Mobile\n(Leitor e Bibliotecário)"]
    end
    subgraph Aplicacao["Camada de Aplicação (Backend)"]
        API["API Gateway / Servidor de Aplicação"]
        Regras["Módulo de Regras de Negócio e Leitura"]
    end
    subgraph Persistencia["Dados & Serviços Externos"]
        BD[("Banco de Dados Relacional\n(PostgreSQL)")]
        Storage["Storage de Arquivos Digitais\n(Arquivos das Obras)"]
        ServicoIA["Serviço Integrado de IA\n(Resumos e Questionários)"]
    end