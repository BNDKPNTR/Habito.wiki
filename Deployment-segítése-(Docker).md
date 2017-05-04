**1. Telepítsük a saját gépünkre a docker-t**

  _Ubuntu:_

  https://docs.docker.com/engine/installation/linux/ubuntu/

  _Windows 10:_

  https://docs.docker.com/docker-for-windows/

  _Más Windows:_

  https://www.docker.com/products/docker-toolbox

**1.1 Docker Image áthelyezése (Docker toolbox/windows)**

Sajnos alapértelmezve a C:\Users\USERDIR\.docker mappába jönnek létre a VM-jeink, és a Docker toolbox-nak nincs alapértelmezett megoldása a mappa áthelyezésre...

Lehetséges megoldások:
https://github.com/docker/toolbox/issues/191

Másoljuk át a C:\Users\USERDIR\.docker mappát a kívánt helyre.
Töröljük a C:\Users\USERDIR\.docker\machine mappát
Hard linkeljük a C:\Users\USERDIR\.docker\machine mappát az új helyre áthelyezett .docker\machine mappával:

mklink /j C:\Users\USERDIR\.docker\machine ...\.docker\machine
  

**2. Töltsük le a repo-t**

**3. Futtassuk a docker build parancsot a repo gyökérben**

Ekkor a Dockerfile alapján készül egy docker image, az imageket a **docker image ls** paranccsal tudjuk listázni.

Kész imageket le tudunk tölteni a Docker-Hub-ról a **docker pull ** parancs segítségével, ha pedig be vagyunk jelentkezve (docker login) akkor a **docker push** paranccsal fel tudjuk tölteni a saját Docker Hub fiókunkra a kívánt image-t.
Ügyelni kell arra, hogy érvényes repository nevet adjunk meg, ezt pedig a **docker tag <image> username/repository** segítségével tehetjük meg, ezután már le fog futni a docker **push username/repository**.

**4. Container indítása**

**docker run <image>** paranccsal el tudjuk indítani a konténerünket, majd ebben a környezetbe tudjuk deployolni a szoftverünket.

Deployment lehetséges megközelítések:

_Chrome + arc welder _
     
_Android OS Containerben, deployment valós csatlakoztatott android készülékre (jelen megoldás)_

_Android Emuláció dockerben, deployment az emulált rendszerre_

**_Cheat sheet:_**

docker build -t imageName.                  // _Image készítése_

docker run -p 4000:80 imageName             // _-p: 4000-es port mappelése a 80-as portra _

docker ps                                   // _Futó konténerek listázása_

docker stop <hash>                          // _Konténer leállítása _

docker ps -a                                // _Összes konténer listázása_

docker kill <hash>                          // _Konténer kilövése_

docker rm <hash>                            // _Konténer eltávolítása_

docker rm $(docker ps -a -q)                // _Összes konténer eltávolítássa_

docker images -a                            // _Összes Image listázása_

docker rmi <imagename>                      // _Adott Image törlése_

docker rmi $(docker images -q)              // _Összes Image eltávolítása_   

docker login                                // _Bejelentkez a Docker-Hub fiókunba_

docker tag <image> username/repository:tag  // _Image megjelölése egy érvényes repository névvel_

docker push username/repository:tag         // _Image feltöltése  Docker-Hub-ra_

docker run username/repository:tag          // _Image futtatása_


