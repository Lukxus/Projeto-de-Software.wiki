

**Nome:** Luiz Octavio Tassinari Saraiva<br>
**TIA:** 32030411




<br><h2>Caso de Doar Tempo – Visão do Voluntário</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW47805859 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW47805859 BCX2" style="display: flex; justify-content: flex-start;"><div id="{e75654ca-4dc1-49f9-8743-4ed8cc9ba127}{131}" class="WACAltTextDescribedBy SCXW47805859 BCX2" aria-hidden="true"></div>

Identificador | UC002
-- | --
Nome | Caso de Doar Tempo
Atores | Voluntário
Sumário | Inscrever o voluntário para trabalhar como ajudante em uma ONG durante a existência de uma campanha 
Complexidade | Média
Regras de negócio | RN2, RN5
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
Voluntário abre tela de Ongs. | Sistema busca por Ongs . <br> Sistema mostra Ongs.
Voluntário abre perfil de Ong. | Sistema mostra perfil da Ong.
Voluntário seleciona opção de doar tempo | Sistema consulta horários disponíveis de trabalho da Ong e do voluntário. <br> Sistema mostra tela com horários disponíveis para trabalho.
Voluntario seleciona horário de trabalho disponível e atividade.  | Sistema notifica envio de email <br> Sistema Envia e-mail de confirmacão para o voluntário.
Voluntário confirma e-mail dentro de 3 horas | Sistema atualiza horários da Ong <br> Sistema atualiza atividades da Ong <br> Sistema atualiza horário do voluntário. <br> Sistema atualiza histórico do Voluntário <br> Sistema envia e-mail avisando a ONG sobre o voluntário.



</div></div></div><!--EndFragment-->
</body>
</html>

<br><h2>Fluxo alternativo – Passo – Sistema consulta horários disponíveis de trabalho da Ong e do Voluntario</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
. |  Sistema consulta horários disponíveis de trabalho na Ong e do Voluntario. <br> Sistema informa que voluntario que ele não tem horário disponíveis condizentes com os horários da Ong. <br> Sistema cancela processo de doar tempo.

</div></div></div><!--EndFragment-->
</body>
</html>


<br><h2>Fluxo alternativo – Passo  – Voluntario não valida e-mail dentro de 3 horas</h2>
<html><body>
<!--StartFragment--><div id="WACViewPanel_ClipboardElement" class="WACEditing EditMode EditingSurfaceBody FireFox WACViewPanel_DisableLegacyKeyCodeAndCharCode usehover" spellcheck="false" style="overflow: hidden; visibility: visible; direction: ltr;" tabindex="0" contenteditable="false"><div class="OutlineElement Ltr SCXW226017528 BCX2" style="direction: ltr;"><div class="TableContainer Ltr SCXW226017528 BCX2" style="display: flex; justify-content: flex-start;"><div id="{185dda94-55a4-443b-a9b7-e935b8703381}{143}" class="WACAltTextDescribedBy SCXW226017528 BCX2" aria-hidden="true"></div>

Ações do ator | Ações do sistema
-- | --
Voluntario não valida e-mail dentro de três horas | Sistema cancela processo de doar tempo.

</div></div></div><!--EndFragment-->
</body>
</html>
