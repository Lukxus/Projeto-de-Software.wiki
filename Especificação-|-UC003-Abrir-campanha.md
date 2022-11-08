**Nome:** Lucas Paulo da Rocha<br>
**TIA:** 32196628

<img width="3199" alt="Caso_de_Uso_-_Rede__Social_1" src="https://user-images.githubusercontent.com/73042947/193381605-c918ccfb-944c-464b-be32-fb6e096d4aa9.png">

<br><h2>Casos de abrir campanha – Visão da ONG</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>
<html>
<body>
<!--StartFragment-->

Identificador | UC003
-- | --
Nome | Abrir campanha
Atores | ONG
Sumário | Juntar Voluntários e ONGs com perfis semelhantes para uma ação
Complexidade | Baixa
Regras de negócio | RN5
Pré-Condições | ONG deve ter conta ativa
Pós-Condições | Informações de datas, local, voluntários, nome e tipo da campanha são armazenadas<br>Campanha é criada
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

<br><h2>Fluxo principal</h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
1 - ONG solicita abertura de campanha | 2 - Sistema processa dados da campanha   <br>2 - Sistema exibe voluntários compatíveis
3 - ONG defini voluntários desejados | 4 - Sistema armazena relacionamento entre voluntário e campanha   <br>5 - Sistema requisita revisão de informações
6 - ONG confirma as informações | 7 - Sistema armazena informações da campanha  <br>8 - Sistema abre campanha <br>9 - Sistema notifica abertura da campanha para ONG   <br>10 - Sistema notifica existência da campanha à voluntários selecionados
<!--EndFragment-->
</body>
</html>

<br><h2>Fluxo de exceção – Passo 1 – ONG não preenche um campo obrigatório </h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
 . | 1 - Sistema reporta o fato e requisita uma nova resposta
2 - ONG corrige os dados informados e o caso de uso prossegue a partir do passo 1 | .

<!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 4 – Perfil de voluntário definido pela ONG não é compatível com nenhum voluntário ativo</h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
. | 1 - Sistema reporta fato, exibe novos voluntários e requisita uma nova resposta
2 - ONG seleciona voluntários desejados e o caso de uso prossegue a partir do passo 4 | .

<br><h2>Fluxo alternativo – Passo 7 – ONG detecta erro nas informações</h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
1 - ONG corrige as informações inseridas erroneamente | 2 - Sistema aceita a correção, e o caso de uso continua a partir do passo 7

<!--EndFragment-->
</body>
</html>