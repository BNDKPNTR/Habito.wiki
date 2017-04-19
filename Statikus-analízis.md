# # # Statikus Analízis
Kódalapú ellenőrzés során többek közt arra törekszünk, hogy különböző segédprogramok segítségével a megírt forráskódot ellenőrizzük a rejtett, bad practice, és esetenként akár szemantikai jellegű hibákat detektáljuk. 

## ## ## Codacy
A Codacy (https://codacy.com) egy online elérhető és használható kód ellenőrző. Legnagyobb előnye, hogy nagyon egyszerűen akár beüzemelhető. A rendszer githubos felhasználóval azonnal használható és a projektek szinkronizálhatóak. A kód ellenőrzési szabályok módosíthatóak és akár saját ellenőrzési mintákat is írhatunk. Azért, hogy a rendszer határait és projektet jobban megismerjük bekapcsoltunk néhány alapértelmezetten kikapcsolt ellenőrzési mintát pl.: "A high number of imports can indicate a high degree of coupling within an object."
