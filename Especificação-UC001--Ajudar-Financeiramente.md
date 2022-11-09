
**Nome:** Thiago Aidar Figueiredo

**TIA:**  32144547

<img width="3075" alt="Caso de Uso - Rede + Social" src="https://user-images.githubusercontent.com/88636387/193379538-01860e29-b380-4bc7-9cf1-c217cd28ef92.png">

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
Regras de Negócio | RN1,RN4,RN8,RN9,RN10, RN11
Pré-condições | Campanha aberta e voluntário estar logado na plataforma.
Pós-condição | Doação com status de “Finalizado” , transferência registrada no sistema e valor arrecadado da campanha alterado.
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
1.Voluntário seleciona opção de doar para a ONG. | 2.Sistema mostra tela perguntando qual será o método de transferência e valor a ser doado.
<br>3.Voluntário informa método de transferência e valor da doação. | 4.Sistema lê informações da doação e continua com o método escolhido pelo voluntário. <br>5.Sistema puxa informações da ONG, passa dados para a instituição financeira e abre uma instância de doação no sistema com status “Não Finalizado”.
6.Entidade Financeira emite transação PIX e envia código PIX para Rede + Social. | 7.Sistema recebe código PIX e mostra na tela do voluntário.
8.Voluntário faz leitura do código PIX e realiza a doação. <br>9.Entidade Financeira aprova transação. <br>10.Entidade Financeira envia o comprovante da transação ao voluntário e notifica a ONG e a Rede + Social. | 11.Sistema recebe notificação da entidade financeira, altera status do pagamento para “Finalizado” e a registra em seu banco de dados com doador, montante e destinatário. <br>13. Sistema notifica voluntário que a doação foi recebida. <br>14. Sistema atualiza o valor arrecadado no site.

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
  | 5.Sistema armazena valor informado e registra instância da doação com status de “Não Finalizado”. <br>6. Sistema gera boleto com layout de sua entidade financeira com as informações do voluntário, ONG e valor informado. <br>7. Sistema abre boleto em nova guia do navegador, registra instância no sistema com status de “Não Finalizado”.
8.Voluntário realiza pagamento do boleto dentro do prazo de 3 dias. <br>9. Entidade Financeira aprova transação. <br>10.Entidade Financeira envia o comprovante da transação ao voluntário e notifica a ONG e a Rede + Social. | Sistema volta ao passo 11 do fluxo principal.

<!--EndFragment-->
</body>
</html>


<h3> Fluxo Alternativo - Passo 5 - Transferência via cartão </h3>

<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 5.Sistema armazena valor informado e registra instância da doação com status de “Não Finalizado”.  <br>6.Sistema abre tela para inserir dados do cartão (Número do cartão, validade, código de segurança e nome do titular).
7.Voluntário preenche informações do cartão. <br>8. Entidade Financeira aprova transação. <br>9.Entidade Financeira envia o comprovante da transação ao voluntário e notifica a ONG e a Rede + Social. | Sistema volta ao passo 11 do fluxo principal.

<!--EndFragment-->
</body>
</html>