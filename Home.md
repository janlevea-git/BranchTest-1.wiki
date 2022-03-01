# Funktiokirjasto

Kirjaston funktioilla luodaan ja puretaan sanomia.

## luo_sanoma -funktio

Funktion syntaksi:
```python
luo_sanoma(arvot, alkumerkki, loppumerkki, erotin, jakaja)
```
* arvot: lista sanomaan kuuluvista mittaustuloksista
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmisteena toimiva jakojäännös lasketaan

Funktio palauttaa merkkijonon, joka koostuu alkumerkistä, arvoista, erottimista, varmistussummasta ja loppumerkistä.

Esimerkkejä funktion käytöstä:
```python
sanoma = luo_sanoma([3000, 4000, 5000, 0], '<', '>', '|', 127)
print(sanoma)

<3000|4000|5000|0|116>
```

## pura_sanoma -funktio

Funktion syntaksi:
```python
pura_sanoma(sanoma, alkumerkki, loppumerkki, erotin, jakaja)
```
* sanoma: luo_sanoma-funktiolla luotu merkkijono
* alkumerkki: erikoismerkki, jolla merkitään sanoman alku
* loppumerkki: erikoismerkki, jolla merkitään sanoman loppu
* erotin: erikoismerkki, joka tulee mittaustulosten väliin
* jakaja: kokonaisluku, jolla varmisteena toimiva jakojäännös lasketaan

Funktio palauttaa arvolistan, virhekoodin ja virheilmoituksen

| Koodi | Virheilmoitus | Syy |
|---|---|---|
0 | Data OK | Sanoma purettu onnistuneesti
1 | Alkumerkki puuttuu | Viestiä ei ole luettu alusta asti
2 | Loppumerkki puuttuu | Viestiä ei ole luettu loppuun asti
3 | Sanoma ei sisällä tarvittavaa dataa, viestissä ainoastaan varmiste | Data, varmistussumma tai erotin puuttuu
4 | Sanoma vahingoittunut, varmistussumma ei täsmää | Sanoman sisältö muuttunut siirron aikana

Funktion toiminta:

![Vuokaavio funktion toiminnasta](https://github.com/janlevea-git/BranchTest-1/blob/development/docs/pictures/PuraSanomaFC.png)

Esimerkki funktion käytöstä:
```python
purettu_sanoma = pura_sanoma(sanoma, '<', '>', '|', 127)
print(purettu_sanoma)

[['3000', '4000', '5000', '0'], 0, 'Data OK']
```