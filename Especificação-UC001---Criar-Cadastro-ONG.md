<h1>Especificação UC001 - Criar Cadastro ONG<h1/>

**Nome:** Thiago Aidar Figueiredo

**TIA:**  32144547


<img width="3335" alt="Caso de Uso - Rede + Social" src="https://user-images.githubusercontent.com/88636387/189545409-c73b1818-7144-4970-8bb0-f4678a490b38.png">
<html>
<h2>Caso de uso - Criar cadastro ONG<h2/>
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
<h2>Fluxo Alternativo – Passo 6 – Termos não aceitos<h2/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 6.1 Sistema encerra o processo de cadastro da ONG.

<!--EndFragment-->
</body>
</html>
<h2>Fluxo Alternativo – Passo 7 – Dados Inválidos ou Não Informados<h2/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
  | 7.1 Sistema informa que os campos do formulário não foram devidamente preenchidos. <br>7.2 Sistema retorna ao passo 6.

<!--EndFragment-->
</body>
</html>
<h2>Fluxo de Exceção: Passo 8 – Email de Confirmação Não Aceito<h2/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Sistema
-- | --
8.1. ONG não responde ou não aceitou termos de afiliação inclusos no email de confirmação. | 8.2. Sistema deleta as informações armazenadas.

<!--EndFragment-->
</body>
</html>
<h2>Fluxo Alternativo – Passo 9 – Afiliação Negada <h2/>
<html>
<body>
<!--StartFragment-->

Ações do Ator | Ações do Ator
-- | --
9.1. Representante da Rede + Social nega afiliação. | 9.2 Sistema envia email informando a ONG que teve sua afiliação negada. <br>9.3 Sistema deleta dados da ONG.

<!--EndFragment-->
</body>
</html>