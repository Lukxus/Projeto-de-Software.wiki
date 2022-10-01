
**Nome:** Thiago Aidar Figueiredo

**TIA:**  32144547

<img width="3075" alt="Caso de Uso - Rede + Social" src="https://user-images.githubusercontent.com/88636387/193379538-01860e29-b380-4bc7-9cf1-c217cd28ef92.png">


<h3>Caso de Uso – Ajudar Financeiramente - Visão voluntário <h3/>
<html>
<body>
<!--StartFragment-->

Identificador | UC001
-- | --
Nome | Ajudar Financeiramente
Atores | Voluntário, Instituição Financeira
Sumário | Voluntário realiza uma doação para uma ONG.
Complexidade | Alta.
Regras de Negócio | RN1, RN4
Pré-condições | Campanha aberta e voluntário estar logado na plataforma.
Pós-condição | Doação realizada.
Pontos de Inclusão | Não há
Pontos de Extensão | Não há

<!--EndFragment-->
</body>
</html>

<h3>Fluxo Principal:<h3/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
Voluntário seleciona opção de doar para a ONG. | Sistema mostra tela perguntando qual será o valor da doação e método de transferência.
Voluntário informa valor da doação e método de transferência. | Sistema envia informações para transferência por PIX/boleto ao voluntário. <br>Sistema informa instituição financeira.
Voluntário realiza transferência. <br>Instituição financeira informa que a transferência foi feita ao sistema. | Sistema recebe confirmação da instituição financeira. <br>Envia uma mensagem de êxito ao voluntário.

<!--EndFragment-->
</body>
</html>

<h3> Fluxos alternativos:  <h3/>
<h3>  Fluxo Alternativo – Passo 6 – Transferência não realizada <h3/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
Voluntário não conclui a transferência. <br>Instituição financeira informa que não identificou transferência. | Sistema pergunta ao voluntário se ainda deseja realizar doação.
Voluntário informa que deseja continuar | Sistema volta ao passo 2

<!--EndFragment-->
</body>
</html>

<h3>Fluxo Alternativo – Passo 6 – Valor da doação incorreto <h3/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
Voluntário clica na opção voltar. | Sistema volta ao passo 2.

<!--EndFragment-->
</body>
</html>