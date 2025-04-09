## 1. Modelo de Processo de Software e Justificativa

Utilizamos o **Modelo de Desenvolvimento Incremental**. Esse modelo é ideal para o nosso projeto porque:

- **Entrega Parcial:** Permite entregas parciais, facilitando a validação contínua junto aos stakeholders.
- **Flexibilidade:** Adapta-se rapidamente às mudanças nas regras de negócio e necessidades dos usuários.
- **Feedback Contínuo:** Favorece a comunicação contínua e o feedback, reduzindo riscos de retrabalho e melhorando a qualidade final do produto.

---

## 2. Stakeholders e seus Impactos

- **Cliente:**  
  - Impacto: Interface intuitiva para solicitar serviços, envio de detalhes, fotos e acompanhamento do status da solicitação.
- **Prestador de Serviço:**  
  - Impacto: Recebe notificações de solicitações próximas, acesso a detalhes e evidências do serviço (fotos/vídeos) e avaliação de performance e confiabilidade.
- **Administrador/Suporte do Sistema:**  
  - Impacto: Gerencia operações, garante a integridade dos dados e resolve problemas técnicos.
- **Operadora Financeira/Sistema de Pagamento:**  
  - Impacto: Processa transações, realiza cobranças, estornos e indenizações (quando necessário), garantindo transações seguras e confiáveis.

---

## 3. Técnica de Coleta de Requisitos

A técnica mais adequada é a **entrevista semiestruturada** com os usuários e stakeholders. Essa abordagem permite:

- Levantar necessidades e expectativas de forma detalhada.
- Obter feedback qualitativo direto sobre usabilidade, performance e funcionalidades.
- Discutir cenários de uso para identificar fluxos e regras de negócio relevantes.

---

## 4. Requisitos Funcionais

- Cadastro, autenticação e gerenciamento de usuários (clientes e prestadores).
- Criação e consulta de solicitações de serviço, incluindo o envio de detalhes, fotos e vídeos.
- Encaminhamento automático de solicitações para prestadores próximos, utilizando geolocalização.
- Módulo para aceitação e recusa de solicitações por parte dos prestadores.
- Registro e acompanhamento do status do serviço (início e conclusão).
- Interface para envio de evidências (fotos e vídeos) no início e final do serviço.
- Mecanismo de verificação do sucesso do serviço e avaliação de reclamações com base nas evidências.
- Processamento financeiro: liberação de pagamento para prestadores, cancelamento do serviço, estorno e aplicação de indenização conforme necessário.
- Chat entre cliente e prestador para alinhamento de serviço e valor do serviço.

---

## 5. Requisitos Não Funcionais

- **Performance:**  
  - Respostas rápidas (idealmente em tempo real) para envio e consulta de solicitações.
  - Baixa latência nas comunicações via API.

- **Segurança:**  
  - Criptografia de dados sensíveis.
  - Autenticação robusta e proteção contra acessos não autorizados.

- **Disponibilidade:**  
  - Sistema com alta disponibilidade (ex.: 99,9% de uptime).
  - Escalabilidade para suportar picos de demanda.

- **Usabilidade:**  
  - Interface intuitiva e responsiva.
  - Fluxo de uso simples para que os usuários realizem suas tarefas sem complicações.

- **Interoperabilidade:**  
  - Integração com APIs de geolocalização e de sistemas de pagamento.
  - Comunicação com outros sistemas necessários ao projeto.

- **Operacional:**  
  - Monitoramento contínuo do sistema.
  - Planos de backup e manutenção.
  - Suporte para atualizações sem interrupções significativas.

---

## 6. Regras de Negócio

- **Verificação de Prestadores e Clientes:** Apenas prestadores e clientes cadastrados e verificados poderão aceitar e enviar solicitações.
- **Encaminhamento de Solicitações:** As solicitações devem ser enviadas apenas para prestadores próximos, utilizando informações de localização geográfica.
- **Cancelamento e Reclamações:** Clientes e prestadores poderão cancelar a solicitação ou abrir reclamação somente quando evidências comprovem o não cumprimento do serviço ou inconsistência.
- **Procedimento em Caso de Falha:** Se o serviço for considerado falho com base nas evidências (fotos/vídeos), o sistema deverá:
  - Cancelar o serviço.
  - Realizar o estorno do valor.
  - Aplicar a indenização devida.
- **Liberação de Pagamento:** O pagamento ao prestador só será liberado após a validação de que o serviço foi realizado com sucesso.


---

## 7. Requisitos de Software por Histórias de Usuário

- **Cliente:**  
  - *Como Cliente, quero me cadastrar e autenticar no sistema para solicitar serviços com segurança.*  
  - *Como Cliente, quero enviar uma solicitação de serviço com detalhes e fotos, para que o prestador entenda minhas necessidades.*  
  - *Como Cliente, quero acompanhar o status da minha solicitação em tempo real, para saber quando o serviço será realizado.*

- **Prestador de Serviço:**  
  - *Como Prestador, quero receber notificações de solicitações próximas à minha localização, para que eu possa aceitar se estiver disponível.*  
  - *Como Prestador, quero enviar fotos e vídeos durante o serviço para documentar o estado do local, garantindo transparência e registro para possíveis reclamações.*  
  - *Como Prestador, quero receber o pagamento somente após a confirmação de que o serviço foi bem-sucedido, para ter segurança de que meu trabalho foi validado.*

- **Administrador:**  
  - *Como Administrador, quero monitorar e gerenciar as operações do sistema (cadastro, solicitações, pagamentos e reclamações), para garantir o funcionamento contínuo e seguro da aplicação.*

- **Operadora Financeira:**  
  - *Como Operadora Financeira, quero integrar o sistema com APIs de pagamento para processar transações de forma segura e eficiente.*

---

Esta documentação integra os conceitos dos diagramas do draw.io e as definições do TÓPICO 1, adaptados ao fluxo do nosso projeto que conecta clientes a prestadores de serviços de forma eficiente.