
Jelenleg Android studio szükséges a JaCoCo futtatásához, Importáljuk Android Studio-ba a projektet, emuláljunk egy android készüléket amin futtassuk a Habitot.

Navigáljunk a projekt gyökérkönyvtárába konzolon keresztül, majd adjuk ki a következő parancs valamelyikét:

_gradlew createDebugCoverageReport_

_gradlew connectedAndroidTest_

Az eredmények a következő mappába kerülnek:
./app/build/reports/coverage/debug

index.html-en keresztül be tudjuk járni a különbözős statisztikákat osztályokra lebontva.


