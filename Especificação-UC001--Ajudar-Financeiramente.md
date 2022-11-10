
**Nome:** Thiago Aidar Figueiredo

**TIA:**  32144547

<h3> Caso de uso - Ajudar Financeiramente </h3>
<html>
<body>
<!--StartFragment-->

Identificador | UC001
-- | --
Nome | Ajudar Financeiramente
Atores | Voluntário, Entidade Financeira
Sumário | Voluntário realiza uma doação para uma ONG.
Complexidade | Alta.
Regras de Negócio | RN1,RN4,RN6,RN7
Pré-condições | Campanha aberta e voluntário estar logado na plataforma.
Pós-condição | Doação finalizada e registrada no sistema e valor arrecadado da campanha alterado.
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
1.Voluntário seleciona opção de doar dinheiro para uma ONG. | 2.Sistema mostra tela perguntando qual será o método de transferência e valor a ser doado.
<br>3.Voluntário informa método de transferência e valor da doação. | 4.Sistema lê e valida informações e puxa informações da ONG. <br>5.Sistema prossegue com método escolhido e requisita geração de código PIX à instituição financeira.
6.Entidade Financeira emite transação PIX e envia código PIX para Rede + Social. | 7.Sistema recebe código PIX e mostra na tela do voluntário.
8.Voluntário faz leitura do código PIX e realiza a doação. <br>9.Entidade Financeira aprova transação. <br>10.Entidade Financeira notifica Rede + Social. | 11.Sistema recebe notificação da entidade financeira e a registra em seu banco de dados a doação e pagamento. <br>13. Sistema atualiza o valor arrecadado no site. <br>14.Sistema notifica voluntário que a doação foi recebida. 
<!--EndFragment-->
</body>
</html>

<h2> Fluxos Alternativos </h2>

<h3> Fluxo Alternativo – Passo 5 – Transferência via boleto </h3>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 5.Sistema prossegue com método informado e puxa dados do voluntário e da ONG. <br>6. Sistema pede geração de boleto à entidade financeira. <br>7. Sistema abre boleto em nova guia do navegador, registra instância no sistema com status de “Não Finalizado”.
8.Entidade Financeira emite boleto e envia a Rede + Social | 9.Sistema abre boleto em nova guia.
10.Voluntário realiza pagamento do boleto. | Sistema volta ao passo 9 do fluxo principal.

<!--EndFragment-->
</body>
</html>


<h3> Fluxo Alternativo - Passo 5 - Transferência via cartão </h3>

<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 5.Sistema busca dados da ONG e prossegue com o método escolhido.  
6.Entidade financeira envia página de pagamento| 7.Sistema armazena e abre página em nova guia para inserir dados do cartão (Número do cartão, validade, código de segurança e nome do titular).
8.Voluntário preenche informações do cartão.  | Sistema volta ao passo 9 do fluxo principal.

<!--EndFragment-->
</body>
</html>