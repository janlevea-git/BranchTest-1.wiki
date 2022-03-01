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

sanoma = <3000|4000|5000|0|116>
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

Esimerkkejä funktion käytöstä:
```python
purettu_sanoma = pura_sanoma(sanoma, '<', '>', '|', 127)
print(purettu_sanoma)

purettu_sanoma = [['3000', '4000', '5000', '0'], 0, 'Data OK']
```

Funktion toiminta:

![Vuokaavio funktion toiminnasta](https://github.com/janlevea-git/BranchTest-1/blob/development/docs/pictures/PuraSanomaFC.png)

Esimarkki funktion käytöstä