Regras aplicadas sobre o conteúdo dos resumos (ver [main.php](https://github.com/ppKrauss/SBPqO-2015/blob/master/src/php/main.php)):
* simbolo de ±: "10±2" ao invés de "10 ± 2" (sem espaços).
* simbolo de ±: "em ±2,5mm" ao invés de "em ± 2,5mm".
* [*non-breaking-hyphen*](https://en.wikipedia.org/wiki/Hyphen#Nonbreaking_hyphens) em intervalos: "1º&amp;#8209;3º quartil e 8,0&amp;#8209;15,0" ao invés de "1º-3º quartil e 8,0-15,0".
* percentual solto gruda a direita: "... 32,7% ..." não "... 32,7 % ..."
* meio-espaço (`&#8239;`) em comparativos de "P" (ou "N") ou de numeros, "p<4" ou "p < 4" fica "p&#8239;<&#8239;4" (espaço menor e sem quebra).
* espaço para fora de sup ou sub: trim para fora quando for o caso. "X<sup>2</sup>&nbsp;X" ao invés de "X<sup>2&nbsp;</sup>X".


<!--

Sugestões de regras complementares no XML ou planilha:
* submeter as instituições das afiliações à normalização no [WAITA](http://wayta.scielo.org/)... Pode-se substituir o campo por um código e normalizar os campos numa planilha.

Sugestões para revisão humana:
* usar corretor ortográfico para inspeção (mínimo de correção).
* nomes sem abreviação, "Mello, Barros RN" seria "Mello SM, Barros RN".
* "9,7±1,3anos" seria "9,7±1,3 anos", com espaço.
* intervalos de percentual: "10-15%" seria "10%−15%" (ao passo que "5−10μm" estaria correto).
* uso do símbolo de litros, "5μl" seria "μL". Ex: "células/mL".
* "divididas em 5 grupos: 1) grupo controle, 2) grupo FPré, 3) ..." seria "... 1) grupo controle; 2) grupo FPré; 3) ...", com ";".
* "controle (n=21, 18,8 anos)" seria "(n=21; 18,8 anos)" com ";".
* coisas estranhas, melhor nem tocar no espaço? como "OR: 1.16; 95%CI: 0.60", seria "OR: 1.16; 95% CI: 0.60"?
* usar produto (middle dot) nas unidades: "nmol F/g" seria "nmol∙F/g" (mais usado que "nmol×F/g") .. requer inventário da revista. Cuidado não é "⋅" (cdot).
* "Nº" não é mesma coisa que "N°", que só deve ser usado em "°C"
* usar logaritmo com sub (ex. log10).
-->