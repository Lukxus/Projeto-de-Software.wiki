<img width="3335" alt="Caso de Uso - Rede + Social" src="https://user-images.githubusercontent.com/88636387/189545409-c73b1818-7144-4970-8bb0-f4678a490b38.png">
<html>
<body>
<!--StartFragment-->

Identificador | UC001
-- | --
Nome | Criar cadastro ONG
Atores | ONG
Sumário | Registro de uma ONG na plataforma.
Complexidade | Alta
Regras de Negócio | RN1, RN2, RN3
Pré-condições | Representante da Rede + Social disponível
Pós-condição | ONG Aprovada/Rejeitada
Pontos de Inclusão | Consultar Cadastro
Pontos de Extensão | Não há

<!--EndFragment-->
</body>
</html>
<h2>Fluxo Principal<h2/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
1.ONG informa seu email. | 2.Sistema procura por cadastros anteriores. <br>3. Sistema exibe formulário inicial (nome da ONG, CNPJ/CPF, senha, endereço comercial, telefone comercial, redes sociais). <br>4. Sistema requer certificação de probidade administrativa, inexigibilidade e detalhamento sobre as atividades realizadas. <br>5. Exibe os termos da plataforma.
6.ONG preenche o formulário e aceita os termos da plataforma. | 7. Sistema válida, armazena as informações e o sistema envia um email de confirmação.
8.ONG verifica email de afiliação. | 9. Rede + Social avalia afiliação da ONG e submete decisão. <br>10. Sistema cria a conta da ONG na plataforma e informa de sua afiliação.
11.ONG passa a ser afiliada a plataforma. |  

<!--EndFragment-->
</body>
</html>
<h2>Fluxos Alternativos:<h2/>
<h3>Fluxo Alternativo – Passo 2 – Cadastro Existente<h3/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 2.1 Sistema informa que a ONG já está cadastrada na plataforma. <br>2.2 Sistema pede para que o representante da organização entre com a senha de seu cadastro.

<!--EndFragment-->
</body>
</html>
