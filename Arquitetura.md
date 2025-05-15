# Projeto de Arquitetura de Software


## 1. Objetivo do Documento

Este documento tem como objetivo apresentar o projeto de arquitetura de software para o sistema proposto, detalhando as escolhas arquiteturais, a estrutura dos componentes, os principais serviços e a relação entre a arquitetura adotada e os requisitos não funcionais do sistema. O intuito é garantir que a solução atenda de forma robusta, escalável e segura às necessidades funcionais e não funcionais identificadas durante a análise dos requisitos.


## 2. Escolha dos Padrões Arquiteturais

Optamos por uma combinação de **Arquitetura em Camadas** e **Microserviços**.

- **Arquitetura em Camadas:**  
  - *Justificativa:*  
    - Separa as responsabilidades (apresentação, aplicação, domínio e infraestrutura), facilitando manutenção, evolução e testes.
    - Permite validação parcial e isolamento de problemas em cada camada.

- **Microserviços:**  
  - *Justificativa:*  
    - Permite escalar serviços críticos (como processamento financeiro, autenticação e notificações) de forma independente.
    - Reduz o impacto de uma falha, já que cada serviço opera de forma isolada, contribuindo para maior resiliência do sistema.

## 3. Projeto de Arquitetura

Este projeto foi elaborado com base nas informações dos requisitos e modelos presentes nos arquivos:
- [RequisitosdeSoftwareeProtótipos.md](c:\Users\Pedro%20Satoru\OneDrive\Área%20de%20Trabalho\clone\RequisitosdeSoftwareeProtótipos.md)
- [ModelagemdeSoftware.md](c:\Users\Pedro%20Satoru\OneDrive\Área%20de%20Trabalho\clone\ModelagemdeSoftware.md)
- [fluxogramas.md](c:\Users\Pedro%20Satoru\OneDrive\Área%20de%20Trabalho\clone\fluxogramas.md)

### Componentes e Camadas


![MicroServicoUpdate](https://github.com/user-attachments/assets/879fb444-4c44-419f-9cf6-f09bf5527013)


1. **Camada de Apresentação (Frontend)**
   - **Componentes:**  
     - Interface Mobile.
     - APIs REST para expor funcionalidades aos usuários.
   - **Responsabilidade:**  
     - Coleta e validação dos dados de entrada (clientes e prestadores).
     - Exibição do status das solicitações, chat e evidências dos serviços.

2. **Camada de Aplicação**
   - **Componentes:**  
     - Controladores, Facades e serviços de orquestração.
   - **Responsabilidade:**  
     - Encaminhar solicitações da camada de apresentação para os serviços adequados.
     - Gerenciar fluxos de negócio, como autenticação, solicitação de serviço, chat e pagamento.

3. **Camada de Domínio (Negócio)**
   - **Componentes:**  
     - Entidades e modelos (Cliente, Prestador, Solicitação, Evidência, etc.).
     - Serviços de domínio com regras e validações do negócio.
   - **Responsabilidade:**  
     - Implementar e centralizar as regras de negócio essenciais.
     - Garantir que as operações estejam de acordo com as regras definidas.

4. **Camada de Infraestrutura**
   - **Componentes:**  
     - Persistência de dados (banco de dados SQL/NoSQL).
     - Integração com APIs externas (pagamento, geolocalização, envio de SMS).
     - Serviços de mensageria para comunicação assíncrona.
   - **Responsabilidade:**  
     - Gerenciar o acesso aos recursos externos.
     - Suportar a robustez e escalabilidade das integrações.

### Microserviços e Serviços Específicos

Dentre os serviços apresentados, destacam-se:

- **Serviço de Autenticação e Cadastro:**  
  - Gerencia o cadastro e autenticação de clientes e prestadores.

- **Serviço de Solicitação e Chat:**  
  - Responsável pelo fluxo de criação, encaminhamento e monitoramento das solicitações de serviço.
  - Gerencia a comunicação em tempo real entre clientes e prestadores.

- **Prestação de serviço**  
  - Gerencia as evidencias do prestador e cliente.
  - Gerencia as avaliações dos prestadores.

- **Serviço de Processamento Financeiro:**  
  - Processa transações, como liberação de pagamento, estornos e aplicação de indenizações.

- **Serviço de Notificações:**  
  - Envia notificações (SMS, push, etc.) para manter os usuários informados sobre o status dos serviços.

### Relacionamento Entre os Componentes

A seguir, um diagrama Mermaid ilustrando o fluxo e os relacionamentos entre os componentes:

````mermaid
graph TD;
   A["Interface do Usuário (Web/Mobile)"] --> B["API de Aplicação"];
    B --> C["Serviço de Autenticação e Cadastro"];
    B --> D["Serviço de Solicitação e Chat"];
    B --> E["Serviço de Processamento Financeiro"];
    B --> F["Serviço de Notificações"];
    B --> X["Serviço de Evidências"];
    X --> Y["Prestador: Evidência Inicial e Final"];
    X --> Z["Cliente: Evidência de Reclamação"];
    C --> G["Domínio: Cliente / Prestador"];
    D --> I["Domínio: Solicitações e Chat"];
    E --> J["Integração com Gateways de Pagamento"];
    F --> K["Integração com APIs Externas (SMS, Geolocalização)"];
    G & I --> L["Persistência (Banco de Dados)"];
````

## 4. Requisitos Não Funcionais

Os seguintes requisitos não funcionais são contemplados:

- **Performance:**  
  - Respostas rápidas e idealmente em tempo real para envio e consulta de solicitações.
  - Baixa latência nas comunicações via API.
  
- **Segurança:**  
  - Criptografia de dados sensíveis (em trânsito e em repouso).
  - Autenticação robusta com proteção contra acessos não autorizados.
  
- **Disponibilidade:**  
  - Sistema com alta disponibilidade (ex. 99,9% uptime).
  - Estrutura escalável para atender picos de demanda sem comprometer o desempenho.
  
- **Usabilidade:**  
  - Interface intuitiva e responsiva para facilitar a interação de usuários (clientes e prestadores).
  
- **Interoperabilidade:**  
  - Integração com APIs de geolocalização e gateways de pagamento.
  - Compatibilidade com outros sistemas necessários ao fluxo do projeto.
  
- **Operacional:**  
  - Monitoramento contínuo para rápida identificação e resolução de problemas.
  - Planos de backup e manutenção para garantir a continuidade do serviço.

## 5. Conclusão

A combinação da Arquitetura em Camadas com Microserviços permite isolar as responsabilidades, facilitando a manutenção, escalabilidade e a evolução do sistema. A separação dos serviços críticos (como autenticação, processamento de pagamento e notificações) em componentes independentes possibilita:

- **Flexibilidade:** Mudanças podem ser implementadas sem impactar o sistema como um todo.
- **Resiliência:** Falhas em um serviço não comprometem os demais.
- **Escalabilidade:** Componentes podem ser escalados independentemente conforme a demanda.

Este projeto de arquitetura atende aos requisitos funcionais e não funcionais definidos, proporcionando uma estrutura robusta, flexível e preparada para futuras integrações e aprimoramentos.