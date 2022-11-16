
**Nome:** Thiago Aidar Figueiredo

**TIA:**  32144547

<h3> Caso de uso - Ajudar Financeiramente </h3>
<html>
<body>
<!--StartFragment-->

Identificador | UC001
-- | --
Nome | Ajudar Financeiramente
Atores | Voluntário, Instituição Financeira
Sumário | Voluntário realiza uma doação para uma ONG.
Complexidade | Alta.
Regras de Negócio | RN1,RN4,RN6,RN7
Pré-condições | Campanha aberta e voluntário estar logado na plataforma.
Pós-condição | Doação finalizada e registrada na campanha e valor arrecadado da campanha alterado.
Pontos de Inclusão | Não há
Pontos de Extensão | Não há

<!--EndFragment-->
</body>
</html>


<h2> Fluxo Principal </h2>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
1.Voluntário busca campanhas ativas. | 2.Sistema busca e exibe campanhas ativas.
3.Voluntário seleciona campanha | 4.Sistema exibe informações da campanha.
5.Voluntário seleciona opção de doar dinheiro para uma ONG. <br>6.Voluntário confirma opção. | 7.Sistema cria doação e vincula doador e ONG. <br>8.Sistema exibe tela com método de pagamento e valor da doação.
8.Voluntário informa método de pagamento e valor da doação.<br>9.Voluntário confirma informações da doação. | 10.Sistema processa informações e vincula método à doação. <br>11.Sistema requisita código PIX à instituição financeira.
12.Entidade Financeira emite transação PIX e envia código PIX para Rede + Social. | 13.Sistema recebe código PIX e mostra na tela do voluntário.
14.Voluntário faz leitura do código PIX e realiza a doação. <br>15.Entidade Financeira aprova transação. <br>16.Entidade Financeira notifica Rede + Social. | 17.Sistema recebe notificação da entidade financeira e a registra a doação na campanha e a data e valor do pagamento. <br>18.Sistema exibe tela de doação concluída. <br>19.Sistema atualiza o valor arrecadado no site. 
<!--EndFragment-->
</body>
</html>

<h2> Fluxos Alternativos </h2>

<h3> Fluxo Alternativo – Passo 11 – Transferência via boleto </h3>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 11.Sistema pede geração de boleto à instituição financeira.
12.Entidade Financeira emite boleto e envia a Rede + Social | 13.Sistema abre boleto em nova guia.
14.Voluntário realiza pagamento do boleto. | Sistema volta ao passo 15 do fluxo principal.

<!--EndFragment-->
</body>
</html>


<h3> Fluxo Alternativo - Passo 11 - Transferência via cartão </h3>

<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 11.Sistema direciona voluntário para a página de pagamento.  
12.Voluntário preenche informações do cartão. <br>13.Voluntário realiza pagamento.  | Sistema volta ao passo 15 do fluxo principal.

<!--EndFragment-->
</body>
</html>