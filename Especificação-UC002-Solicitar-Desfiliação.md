

**Nome:** Luiz Octavio Tassinari Saraiva<br>
**TIA:** 32030411


![image](https://user-images.githubusercontent.com/83554105/193379328-b978e592-b5ea-4655-b072-bd3c9f492b25.png)




<br><h2>Caso de Solicitar Desfiliação – Visão da ONG</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>

Identificador | UC002
-- | --
Nome | Solicitar Desfiliação
Atores | ONG
Sumário | Permitir que a ONG se desfilie do sistema Rede + Social
Complexidade | Baixa
Regras de negócio | RN2, RN3 
Pré-Condições | ONG estar afiliada e com sessão de uso aberta válida 
Pós-Condições | Informações de filiação são apagadas. 
Ponto de Inclusão | Não há
Ponto de Extensão | Não há 

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo principal</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW92586237 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW92586237 BCX2" style="display: flex; justify-content: flex-start;"><div id="{a5e58b15-b16d-4035-9d79-5aa0b85efc1d}{78}" class="WACAltTextDescribedBy SCXW92586237 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
ONG solicita desfiliação do sistema <br> ONG confirma login e senha | Sistema valida as informações de afiliação.  <br> Sistema envia um e-mail confirmando o pedido de desfiliação
ONG valida E-mail de confirmação | Sistema apaga as informações da ONG. 



</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 3 – Login ou senha estão incorretos</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
.| Sistema valida as informações de afiliação <br> O sistema envia e-mail informando que o login ou senha estão incorretos.

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo exceção– Passo 5 – ONG não valida a tempo o e-mail de confirmação</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW143757845 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW143757845 BCX2" style="display: flex; justify-content: flex-start;"><div id="{97135be1-1678-4acb-8d0d-f693cc64e8dc}{34}" class="WACAltTextDescribedBy SCXW143757845 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
ONG não valida e-mail no tempo esperado | Sistema envia um e-mail informando que o processo de desfiliação foi interrompido

</div></div></div><!--EndFragment-->
</body>
</html>



</div></div></div><!--EndFragment-->
</body>
</html>