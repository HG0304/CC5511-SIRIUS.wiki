Welcome to the CC5511-ENG-DE-SOFTWARE wiki!


# Cadastro de Clientes:
![Cadastro_Cliente](https://github.com/HG0304/CC5511-ENG-DE-SOFTWARE/blob/main/Fluxogramas/Cadastro_cliente.png)


| **Nome da Tarefa**      | **Preenchimento dos Dados**                                                   |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados pessoais do cliente (nome, CPF, endereço, etc.).                        |  
| **Detalhamento**        | O cliente preenche os campos obrigatórios no formulário de cadastro.          |  
| **Dados de Saída**      | Dados preenchidos e enviados para processamento.                              |  

| **Nome da Tarefa**      | **Processamento dos Dados**                                                   |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados preenchidos pelo cliente.                                               |  
| **Detalhamento**        | O sistema verifica a validade e a integridade dos dados fornecidos.           |  
| **Dados de Saída**      | Dados validados ou identificação de inconsistências.                          |  

| **Nome da Tarefa**      | **Dados Possíveis?**                                                          |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados validados pelo sistema.                                                 |  
| **Detalhamento**        | O sistema verifica se os dados são únicos e válidos (não repetidos ou inválidos). |  
| **Dados de Saída**      | Decisão: dados válidos (Sim) ou inválidos/repetidos (Não).                    |  

| **Nome da Tarefa**      | **Mensagem de Dados Repetidos ou Inválidos**                                  |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados identificados como repetidos ou inválidos.                              |  
| **Detalhamento**        | O sistema exibe uma mensagem informando que os dados são repetidos ou inválidos. |  
| **Dados de Saída**      | Cliente notificado para corrigir os dados.                                    |  

| **Nome da Tarefa**      | **Possui Antecedentes Criminais?**                                            |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados validados e verificados como únicos.                                    |  
| **Detalhamento**        | O sistema verifica se o cliente possui antecedentes criminais.                |  
| **Dados de Saída**      | Decisão: cliente com antecedentes (Sim) ou sem antecedentes (Não).            |  

| **Nome da Tarefa**      | **Mensagem de Cadastro Não Permitido**                                        |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Cliente identificado com antecedentes criminais.                              |  
| **Detalhamento**        | O sistema exibe uma mensagem informando que o cadastro não pode ser realizado. |  
| **Dados de Saída**      | Cliente notificado sobre a impossibilidade de cadastro.                       |  

| **Nome da Tarefa**      | **Armazenamento de Clientes Inaptos**                                         |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do cliente com antecedentes criminais.                                  |  
| **Detalhamento**        | O sistema armazena os dados do cliente em um banco de dados de inaptos.       |  
| **Dados de Saída**      | Dados do cliente armazenados no banco de inaptos.                             |  

| **Nome da Tarefa**      | **Armazenamento de Clientes Aprovados**                                       |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do cliente sem antecedentes criminais.                                  |  
| **Detalhamento**        | O sistema armazena os dados do cliente no banco de dados de aprovados.        |  
| **Dados de Saída**      | Dados do cliente armazenados no banco de aprovados.                           |  

| **Nome da Tarefa**      | **Mensagem de Cadastro Concluído**                                            |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do cliente armazenados no banco de aprovados.                           |  
| **Detalhamento**        | O sistema exibe uma mensagem informando que o cadastro foi concluído com sucesso. |  
| **Dados de Saída**      | Cliente notificado sobre o sucesso do cadastro.                               |  

| **Nome da Tarefa**      | **Fim do Cadastro**                                                           |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Processo de cadastro concluído.                                               |  
| **Detalhamento**        | O sistema encerra o fluxo de cadastro.                                        |  
| **Dados de Saída**      | Fluxo finalizado.                                                             |  


# Cadastro de Prestadores:
![](https://github.com/HG0304/CC5511-ENG-DE-SOFTWARE/blob/main/Fluxogramas/Cadastro_prestadores.png)


| **Nome da Tarefa**      | **Preenchimento dos Dados e Envio da Área de Atuação e Documentos**            |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados pessoais do prestador (nome, CPF, endereço, etc.), área de atuação e documentos (certificados, vídeos, fotos, cursos). |  
| **Detalhamento**        | O prestador preenche os campos obrigatórios no formulário de cadastro, seleciona a área de atuação e envia documentos que comprovem suas habilidades. |  
| **Dados de Saída**      | Dados preenchidos, área de atuação e documentos enviados para processamento.   |  

| **Nome da Tarefa**      | **Processamento dos Dados**                                                   |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados preenchidos pelo prestador e documentos enviados.                       |  
| **Detalhamento**        | O sistema verifica a validade e a integridade dos dados e documentos fornecidos. |  
| **Dados de Saída**      | Dados validados ou identificação de inconsistências.                          |  

| **Nome da Tarefa**      | **Dados Possíveis?**                                                          |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados e documentos validados pelo sistema.                                    |  
| **Detalhamento**        | O sistema verifica se os dados e documentos são válidos e únicos.             |  
| **Dados de Saída**      | Decisão: dados válidos (Sim) ou inválidos/repetidos (Não).                    |  

| **Nome da Tarefa**      | **Mensagem de Dados Repetidos ou Inválidos**                                  |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados ou documentos identificados como repetidos ou inválidos.                |  
| **Detalhamento**        | O sistema exibe uma mensagem informando que os dados ou documentos são inválidos. |  
| **Dados de Saída**      | Prestador notificado para corrigir os dados ou reenviar documentos.           |  

| **Nome da Tarefa**      | **Possui Antecedentes Criminais?**                                            |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados validados e verificados como únicos.                                    |  
| **Detalhamento**        | O sistema verifica se o prestador possui antecedentes criminais.              |  
| **Dados de Saída**      | Decisão: prestador com antecedentes (Sim) ou sem antecedentes (Não).          |  

| **Nome da Tarefa**      | **Mensagem de Cadastro Não Permitido**                                        |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Prestador identificado com antecedentes criminais.                            |  
| **Detalhamento**        | O sistema exibe uma mensagem informando que o cadastro não pode ser realizado. |  
| **Dados de Saída**      | Prestador notificado sobre a impossibilidade de cadastro.                     |  

| **Nome da Tarefa**      | **Armazenamento de Prestadores Inaptos**                                      |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do prestador com antecedentes criminais.                                |  
| **Detalhamento**        | O sistema armazena os dados do prestador em um banco de dados de inaptos.     |  
| **Dados de Saída**      | Dados do prestador armazenados no banco de inaptos.                           |  

| **Nome da Tarefa**      | **Está Apto para Prestar o Serviço Selecionado?**                             |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do prestador sem antecedentes criminais.                                |  
| **Detalhamento**        | O sistema verifica se o prestador está apto para o serviço selecionado.       |  
| **Dados de Saída**      | Decisão: apto (Sim) ou não apto (Não).                                        |  

| **Nome da Tarefa**      | **Solicitação para Reenviar Documentos ou Alterar a Área de Atuação**         |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Prestador identificado como não apto para o serviço selecionado.              |  
| **Detalhamento**        | O sistema solicita que o prestador reenvie documentos ou altere a área de atuação. |  
| **Dados de Saída**      | Prestador notificado para reenviar documentos ou alterar a área de atuação.   |  

| **Nome da Tarefa**      | **Armazenamento de Prestadores Aprovados**                                    |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do prestador apto para o serviço selecionado.                           |  
| **Detalhamento**        | O sistema armazena os dados do prestador no banco de dados de aprovados.      |  
| **Dados de Saída**      | Dados do prestador armazenados no banco de aprovados.                         |  
# Solicitação de Serviço:
![](https://github.com/HG0304/CC5511-ENG-DE-SOFTWARE/blob/main/Fluxogramas/Solicitacao_de_servico.png)
| **Nome da Tarefa**      | **Login**                                                                     |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Credenciais do cliente (e-mail, senha).                                       |  
| **Detalhamento**        | O cliente insere seus dados para autenticação no sistema.                     |  
| **Dados de Saída**      | Acesso concedido ao sistema.                                                  |  

| **Nome da Tarefa**      | **Seleção do Serviço**                                                        |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Catálogo de serviços disponíveis.                                             |  
| **Detalhamento**        | O cliente escolhe o tipo de serviço desejado (ex: reparo, instalação).        |  
| **Dados de Saída**      | Serviço selecionado.                                                          |  

| **Nome da Tarefa**      | **Seleção de Nível**                                                          |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Opções de níveis (iniciante, intermediário, profissional).                    |  
| **Detalhamento**        | O cliente define o nível de expertise desejado para o prestador.              |  
| **Dados de Saída**      | Nível selecionado.                                                            |  

| **Nome da Tarefa**      | **Preenchimento de Detalhes**                                                 |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Campos para descrição e upload de fotos.                                      |  
| **Detalhamento**        | O cliente descreve o problema e anexa imagens para contextualizar o serviço.  |  
| **Dados de Saída**      | Descrição detalhada e arquivos enviados.                                      |  

| **Nome da Tarefa**      | **Envio da Solicitação**                                                      |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Dados do serviço (descrição, nível, fotos).                                   |  
| **Detalhamento**        | O sistema envia a solicitação para processamento no servidor.                 |  
| **Dados de Saída**      | Solicitação registrada no banco de dados.                                     |  

| **Nome da Tarefa**      | **Envio para Prestadores**                                                    |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Localização do cliente e critérios de busca.                                  |  
| **Detalhamento**        | O sistema identifica prestadores próximos e envia a solicitação.              |  
| **Dados de Saída**      | Solicitação distribuída aos prestadores.                                      |  

| **Nome da Tarefa**      | **Aceitação do Prestador**                                                    |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Detalhes da solicitação (serviço, nível).                                     |  
| **Detalhamento**        | O prestador avalia a solicitação e decide se aceita ou recusa.                |  
| **Dados de Saída**      | Resposta do prestador (aceito/recusado).                                      | 

| **Nome da Tarefa**      | **Verificação de 3 Tentativas**                                               |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Contador de tentativas de envio.                                              |  
| **Detalhamento**        | O sistema verifica se a solicitação já foi reenviada 3 vezes.                 |  
| **Dados de Saída**      | Decisão: continuar ou cancelar o processo.                                    |   

| **Nome da Tarefa**      | **Início do Chat**                                                            |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Contato do cliente e prestador.                                               |  
| **Detalhamento**        | O sistema abre um canal de comunicação direta entre cliente e prestador.      |  
| **Dados de Saída**      | Chat ativo para negociação.                                                   |  

| **Nome da Tarefa**      | **Negociação de Valores**                                                     |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Proposta inicial do prestador.                                                |  
| **Detalhamento**        | Cliente e prestador discutem valores e condições do serviço.                  |  
| **Dados de Saída**      | Valor acordado ou impasse.                                                    |  

| **Nome da Tarefa**      | **Confirmação de Pagamento**                                                  |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Método de pagamento do cliente.                                               |  
| **Detalhamento**        | O sistema processa o pagamento após acordo entre as partes.                   |  
| **Dados de Saída**      | Pagamento confirmado ou falha.                                                |  

| **Nome da Tarefa**      | **Tentar Novamente (Pagamento)**                                              |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Status de falha no pagamento.                                                 |  
| **Detalhamento**        | O cliente escolhe tentar outro método de pagamento em caso de falha.          |  
| **Dados de Saída**      | Nova tentativa ou cancelamento.                                               |  

| **Nome da Tarefa**      | **Fim do Fluxograma e inicio do Fluxograma de Prestação de Serviço**                                                         |  
|-------------------------|-------------------------------------------------------------------------------|  
| **Dados de Entrada**    | Confirmação de conclusão do serviço.                                          |  
| **Detalhamento**        | O sistema registra o término do processo e encerra o fluxo e iniciasse o próximo.                   |  
| **Dados de Saída**      | Processo finalizado e inicio do próximo fluxograma.                                      |  
# Prestação de Serviços:
![](https://github.com/HG0304/CC5511-ENG-DE-SOFTWARE/blob/main/Fluxogramas/Prestacao_de_servico.png)








