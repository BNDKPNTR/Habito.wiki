#  Statikus Analízis
Kódalapú ellenőrzés során többek közt arra törekszünk, hogy különböző segédprogramok segítségével a megírt forráskódot ellenőrizzük a rejtett, bad practice, és esetenként akár szemantikai jellegű hibákat detektáljuk. 

## Codacy
A Codacy (https://codacy.com) egy online elérhető és használható kód ellenőrző. Legnagyobb előnye, hogy nagyon egyszerűen akár beüzemelhető. A rendszer githubos felhasználóval azonnal használható és a projektek szinkronizálhatóak. A kód ellenőrzési szabályok módosíthatóak és akár saját ellenőrzési mintákat is írhatunk. Azért, hogy a rendszer határait és projektet jobban megismerjük bekapcsoltunk néhány alapértelmezetten kikapcsolt ellenőrzési mintát pl.: "A high number of imports can indicate a high degree of coupling within an object."

### Megoldás menete
A codacy által kiszűrt issue-k közül párat kiválasztva azokat hozzáadjuk a github projekthez. Ezután létrehozunk 1-1 saját branchet amelyen tovább dolgozunk. A repo-t klónozzuk saját gépre amelyben kijavítjuk az egyes hibákat, majd a committált változásokat pusholjuk saját branchre. Ezután ezen pull requestet kérve megadjuk, hogy a branch mely issuekhoz tartozó megoldást tartalmazza így merge esetén azok automatikusan bezárulnak. Egy csapattársat megadva reviewer-nek , ő felülvizsgálja a kódot, majd ha mindent renben talál, elfogadja és mehet a merge a master-be.