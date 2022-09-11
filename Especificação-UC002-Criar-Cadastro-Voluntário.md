# **Especificação | UC003 - Recomendar voluntário**

**Nome:** Luiz Octavio Tassinari Saraiva<br>
**TIA:** 32030411

<img width="3851" alt="Caso de Uso - Rede + Social(2)" src="![image](https://user-images.githubusercontent.com/83554105/189545768-bb90f374-ec15-48db-b863-e55d24040cd6.png)">

<br><h2>Casos de recomendar voluntário – Visão da ONG e Voluntário</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>

Identificador | UC003
-- | --
Nome | Recomendar voluntário
Atores | Voluntário e ONG
Sumário | Juntar Voluntários e ONGs com perfis semelhantes
Complexidade | Baixa
Regras de negócio | RN1, RN2, RN3 e RN4
Pré-Condições | ONG e Voluntário devem ter cadastro válido
Pós-Condições | Informações são armazenadas
Ponto de Inclusão | Não há
Ponto de Extensão | Avaliar recomendação Aceitar recomendação

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo principal</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW92586237 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW92586237 BCX2" style="display: flex; justify-content: flex-start;"><div id="{a5e58b15-b16d-4035-9d79-5aa0b85efc1d}{78}" class="WACAltTextDescribedBy SCXW92586237 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
ONG começa a aceitar afiliações | Sistema consulta voluntários cadastrados não afiliados à ONGs<br>Sistema analisa horários e localização da ONG<br>Sistema analisa horários e localização do voluntário<br>Sistema exibe voluntários<br>
ONG demonstra interesse em um voluntário | Sistema repassa interesse da ONG ao voluntário
Voluntário avalia interesse das ONGs<br>Voluntário aceita os termos da parceira | Sistema repassa aceite do voluntário a ONG
ONG aceita os termos de parceria | Sistema atualiza as informações do voluntário<br>Sistema atualiza as informações da ONG<br>Sistema notifica o voluntário que a afiliação foi concluída<br>Sistema notifica a ONG que a afiliação foi concluída

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 6 – ONG não demonstra interesse em voluntários</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
ONG não demonstra interesse em voluntários | Sistema procura novos voluntários

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 8 – Voluntário não aceita interesse da ONG</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW143757845 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW143757845 BCX2" style="display: flex; justify-content: flex-start;"><div id="{97135be1-1678-4acb-8d0d-f693cc64e8dc}{34}" class="WACAltTextDescribedBy SCXW143757845 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
Voluntário não aceita interesse da ONG | Sistema informa ONG sobre o não do voluntário<br>Sistema finaliza processo de afiliação

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo 9 – Voluntário não aceita os termos da parceira</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW58906199 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW58906199 BCX2" style="display: flex; justify-content: flex-start;"><div id="{3f51f95d-81ad-4951-8484-9df6577c6b9c}{45}" class="WACAltTextDescribedBy SCXW58906199 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
Voluntário não aceita os termos da parceira ONG-Voluntário | Sistema notifica ONG sobre o não aceite do voluntário<br>Sistema finaliza processo de afiliação

</div></div></div><!--EndFragment-->
</body>
</html>