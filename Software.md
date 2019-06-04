

## Model pletačky je naprogramován přesně podle originálu
### Co to vlastně dělá?

1. Po zapnutí se zobrazí "**ANGE 19K**" → "**OD KUBY**"
2. Načítací tabulka "**Loading...**"
3. Smyčka (Loop)
	* Kontrola tlačítek
		* Pomalu / rychle
		* Jedu / stojím
	* Nastavení led diod
	* Pletení lýtka
	* Pletení paty
	* Pletení nártu
	* Pletení špice
	* Vypadnutí ponožky

#### Časy jednotlivých operací

| Operace | lýtko | pata | nárt | špice | pauza |
|-------|:------:|:--:|--|--|--|
|v ms|5000|3500|5000|3500|4000|



### Co bych chtěl, aby to umělo

 - [ ] Chybové hlášky