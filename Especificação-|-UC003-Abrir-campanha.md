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
Regras de negócio | N]ao há
Pré-Condições | ONG deve ter afiliação e sessão aberta válida
Pós-Condições | Informações são armazenadas
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

<br><h2>Fluxo principal</h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
ONG solicita abertura de campanha | Sistema solicita dados da campanha
ONG informa dados da campanha | Sistema solicita objetivo da campanha
ONG descreve a campanha | Sistema requisita revisão de informações
ONG confirma as informações | Sistema abre campanha Sistema exibe campanha para voluntário

<!--EndFragment-->
</body>
</html>

<br><h2>Fluxo de exceção – Passo 5 – ONG não preenche um campo obrigatório </h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
 . | Sistema reporta o fato e requisita uma nova resposta
ONG corrige os dados informados e o caso de uso prossegue a partir do passo 5 | .

<!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 7 – ONG detecta erro nas informações</h2>
<html>
<body>
<!--StartFragment-->

Ações do ator | Ações do sistema
-- | --
ONG corrige a informação inserida erroneamente | Sistema aceita a correção, e o caso de uso continua a partir do passo 7

<!--EndFragment-->
</body>
</html>