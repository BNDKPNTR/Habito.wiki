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
