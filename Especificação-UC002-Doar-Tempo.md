

**Nome:** Luiz Octavio Tassinari Saraiva<br>
**TIA:** 32030411


![image](https://user-images.githubusercontent.com/83554105/197400453-0287f001-6e05-45e1-8ec4-58514ec9fc00.png)




<br><h2>Caso de Doar Tempo – Visão do Voluntário</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>

Identificador | UC002
-- | --
Nome | Caso de Doar Tempo
Atores | Voluntário
Sumário | Inscrever o voluntário para trabalhar como ajudante em uma ONG durante a existência de uma campanha 
Complexidade | Média
Regras de negócio | RN2
Pré-Condições | Campanha aberta, voluntario deve estar afiliado e com sessão de uso aberta válida.  
Pós-Condições | Voluntário inscrito para doar seu tempo para a campanha e associação entre voluntario e ONG é armazenada. 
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
Voluntário seleciona opção de doar tempo | Sistema abre tela para que dados de localização e de horários disponíveis sejam informados 
Voluntario preenche os campos com os seus dados  | Sistema Verifica dados <br>  Sistema envia e-mail para o voluntario confirmando a inscrição como ajudante na campanha.
Voluntário valida e-mail dentro de três horas. | Sistema salva os dados da relação Voluntário e ONG <br> Sistema envia e-mail avisando a ONG sobre o voluntario.



</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo – Sistema verifica dados</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
. |  Sistema Verifica dados. <br> Sistema abre um aviso dizendo que as informações são incompatíveis com a ONG. 

</div></div></div><!--EndFragment-->
</body>
</html>

</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo  – Voluntario não valida e-mail dentro de 3 horas</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
Voluntario não valida e-mail dentro de três horas |  Sistema cancela processo de associação

</div></div></div><!--EndFragment-->
</body>
</html>

</div></div></div><!--EndFragment-->
</body>
</html>