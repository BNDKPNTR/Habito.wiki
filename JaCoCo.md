
Jelenleg Android studio szükséges a JaCoCo futtatásához, Importáljuk Android Studio-ba a projektet, emuláljunk egy android készüléket amin futtassuk a Habitot.

Navigáljunk a projekt gyökérkönyvtárába konzolon keresztül, majd adjuk ki a következő parancs valamelyikét:

gradlew createDebugCoverageReport
gradlew connectedAndroidTest

Az eredmények a következő mappába kerülnek:
./app/build/reports/coverage/debug


