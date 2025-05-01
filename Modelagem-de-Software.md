# Diagrama de Contexto

---
![Cadastro_Cliente](https://github.com/HG0304/CC5511-SIRIUS/blob/main/Fluxogramas/Diagrama_contextoFinal.png)

# Diagrama de caso de uso

---

![Diagrama_casos_de_uso](https://raw.githubusercontent.com/HG0304/CC5511-SIRIUS/refs/heads/main/Fluxogramas/Diagrama_de_caso_de_uso.png)

## Caso de Uso 1: Cadastrar Clientes
- **Ator Principal:** Cliente
- **Descrição:** O cliente realiza o cadastro no sistema, preenchendo seus dados pessoais e confirmando o número de celular.
- **Pós-condição:** Cadastrar cliente no sistema.
- **Fluxo Principal:**
  1. O cliente insere o número de celular.
  2. O sistema envia um SMS para confirmação.
  3. O cliente confirma o número.
  4. O cliente preenche os dados necessários.
  5. O sistema verifica se os dados são válidos e únicos.
  6. O sistema verifica antecedentes criminais.
  6. O sistema armazena os dados no banco de dados e finaliza o cadastro.
- **Fluxo de Erro:**
  - Caso os dados sejam inválidos ou repetidos, o sistema exibe uma mensagem de erro.
  - Caso o usuário tenha antecedentes criminais o sistema impede a criação da conta 


---

## Caso de Uso 2: Cadastrar Prestadores
- **Ator Principal:** Prestador de Serviço
- **Descrição:** O prestador realiza o cadastro no sistema, incluindo a verificação de antecedentes criminais e aptidão para o serviço.
- **Pós-condição:** Cadastrar prestador no sistema.
- **Fluxo Principal:**
  1. O prestadores insere o número de celular.
  2. O sistema envia um SMS para confirmação.
  3. O prestador confirma o número.
  4. O prestador preenche os dados necessários e serviços que deseja realizar.
  5. O prestador envia os documentos provando aptidão para realizar os serviços.
  6. O sistema verifica se os dados são válidos e únicos.
  7. O sistema verifica antecedentes criminais.
  8. Caso aprovado, o sistema verifica a aptidão para o serviço.
  9. O sistema armazena os dados no banco de dados e finaliza o cadastro.
- **Fluxo de Erro:**
  - Caso o prestador tenha antecedentes criminais, o cadastro é rejeitado.
  - Caso o prestador não seja apto para o serviço, o sistema solicita a alteração do serviço ou documentos.

  

---

## Caso de Uso 3: Solicitar Serviço
- **Ator Principal:** Cliente e Prestador
- **Descrição:** O cliente solicita um serviço, preenchendo os detalhes e enviando informações adicionais.
- **Pré-condição:** Cliente e prestador estarem logados.
- **Pós-condição:** Inicio da realização do serviço.
- **Fluxo Principal:**
  1. O cliente seleciona o serviço desejado.
  2. O cliente seleciona o nível de serviço que deseja
  2. O cliente preenche os detalhes do serviço e envia fotos/vídeos.
  3. O sistema encaminha a solicitação para prestadores próximos.
  4. Um prestador aceita a solicitação.
  5. Inicio de um chat para negociação de valores e como será realizado o serviço.
  6. O cliente envia o pagamento
- **Fluxo Alternativo:**
  - Caso nenhum prestador aceite, o sistema tenta novamente até três vezes.
  - Caso o limite seja atingido, o cliente é notificado.
  - Caso ambas as partes não entrem em acordo, o serviço será enviado aos prestadores mais proximos.
  - Caso o pagamento não seja realizado o pedido é cancelado

---

## Caso de Uso 4: Prestar Serviço
- **Ator Principal:** Prestador de Serviço e Cliente
- **Descrição:** O prestador realiza o serviço solicitado pelo cliente.
- **Pré-condição:** Pagamento ser processado.
- **Pós-condição:** Envio do pagamento.
- **Fluxo Principal:**
  1. O prestador aceita o serviço e se dirige ao local.
  2. O sistema verifica se o serviço coincide com a descrição.
  3. O prestador envia fotos/vídeos iniciais.
  4. O prestador realiza o serviço.
  5. O prestador envia fotos/vídeos finais.
  6. O cliente verifica o sucesso do serviço.
  7. O sistema processa o pagamento e finaliza o serviço.
- **Fluxo de Erro:**
  - Caso o serviço não coincida com a descrição, o sistema cancela o serviço e realiza o estorno.

---

## Caso de Uso 5: Reclamar Falha
- **Ator Principal:** Cliente e Administrador
- **Descrição:** O cliente abre uma reclamação caso o serviço não tenha sido realizado corretamente.
- **Pré-condição:** Serviço ter algum problema.
- **Pós-condição:** Estorno ao cliente.
- **Fluxo Principal:**
  1. O cliente envia fotos/vídeos comprovando a falha.
  2. O administrador verifica a validade da reclamação.
  3. Caso válida, o sistema cancela o serviço, realiza o estorno e aplica indenização.
- **Fluxo Alternativo:**
  - Caso a reclamação seja rejeitada, o cliente pode recorrer.
  - Caso inválida, o sistema rejeita a reclamação.
---

## Caso de Uso 6: Avaliar Serviço
- **Ator Principal:** Cliente
- **Descrição:** O cliente avalia o serviço após sua conclusão.
- **Pré-condição:** Serviço ser realizado.
- **Pós-condição:** Atualizar nota do prestador.
- **Fluxo Principal:**
  1. O cliente avalia o prestador com base na qualidade do serviço.
  2. O sistema armazena a avaliação e atualiza a reputação do prestador.


---------------------------------------------------------------------------------------------------------------------------------------------------------
# Diagrama de Classe e dominio do Sistema

```mermaid
classDiagram
    class Cliente {
      + int id
      + string nomeCompleto
      + string celular
      + string cpf
      + string RG
      + date dataNascimento
      + date expedicaoRg
      + string nomePai
      + string nomeMae
      + bool status
    }

    class Prestador {
      + int id
      + string nomeCompleto
      + string celular
      + string cpf
      + string RG
      + date dataNascimento
      + date expedicaoRg
      + string nomePai
      + string nomeMae
      + bool status
      + img foto3x4
      + img comprovanteResidencia
      + img comprovanteTrabalho
      + int nota
      + string sexo
      + string localização atual
    }

    class Servico {
      + int id
      + string descricao
      + float valor
      + status StatusServico
      + string localização
    }

    class Evidencia {
      + int id
      + string tipo
      + datetime dataEnvio
      + img foto
      + blob video
    }

    class Pagamento {
      + int id
      + float valor
      + bool status
    }

    class Reclamacao {
      + int id
      + string descricao
      + string status
    }

    %% Associações de Domínio %%
    Cliente   "1"    -- "0..*" Servico    : solicita
    Cliente   "1"    -- "1*" Pagamento    : realiza
    Prestador "1"    -- "0..*" Servico    : executa
    Servico   "1"    -- "1..*" Evidencia  : gera
    Servico   "1"    -- "1"    Pagamento  : possui
    Servico   "1"    -- "0..*" Reclamacao : gera
    Cliente   "1"    -- "0..*" Reclamacao : abre
    Reclamacao "1"    -- "1..*" Evidencia  : possui

``` 



