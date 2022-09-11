# **Especificação | UC003 - Recomendar voluntário**

**Nome:** Luiz Octavio Tassinari Saraiva<br>
**TIA:** 32030411

![Captura de tela 2022-09-11 163316](https://user-images.githubusercontent.com/83554105/189545814-b2c317da-0e67-41c8-b459-831c57598618.png)


<br><h2>Caso de cadastrar voluntário – Visão do Voluntário</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>

Identificador | UC002
-- | --
Nome | Cadastra Voluntário
Atores | Voluntário
Sumário | Permitir que o voluntário se cadastre na plataforma da Rede + Social 
Complexidade | Baixa
Regras de negócio | 
Pré-Condições | Não há
Pós-Condições | Informações são armazenadas
Ponto de Inclusão | Não há
Ponto de Extensão | Verifica cadastro 

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo principal</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW92586237 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW92586237 BCX2" style="display: flex; justify-content: flex-start;"><div id="{a5e58b15-b16d-4035-9d79-5aa0b85efc1d}{78}" class="WACAltTextDescribedBy SCXW92586237 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
Voluntário informa e-mail | O Sistema verifica se o e-mail já está cadastrado no sistema. <br>
Voluntario providência dados cadastrais (CPF, Nome completo, telefone, endereço, área que deseja atuar e horário de disponibilidade). <br> Voluntário aceita os termos de serviço | O sistema verifica se as informações recebidas são válidas. <br> Sistema envia e-mail para o voluntario pedindo a confirmação da conclusão do cadastro. <br>
Voluntario confirma e-mail recebido dentro de 3 horas.  | Sistema envia e-mail confirmando notificando sucesso da operação <br>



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