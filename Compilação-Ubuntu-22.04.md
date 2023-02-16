# OTClient
`Supported OS`
`Ubuntu 22.04`
**1. Instale os softwares necessários**
O comando a baixo vai instalar as dependencias + cmake + git.

Git será usado para baixar o código fonte e o cmake para a compilação.

```sudo apt update```

```sudo apt dist-upgrade```

```sudo apt install git cmake build-essential autoconf libtool ca-certificates curl zip unzip tar pkg-config ninja-build libglew-dev libx11-dev ccache linux-headers-$(uname -r)```

**Update cmake**

`sudo apt remove --purge cmake`

`hash -r`

`sudo apt install snapd`

`sudo snap install cmake --classic`

`cmake --version`

`Install vcpkg`

`cd ~`

`git clone https://github.com/microsoft/vcpkg`

`cd vcpkg`

`./bootstrap-vcpkg.sh`

`cd ..`

**2. Baixando código fonte**

`git clone --depth 1 https://github.com/mehah/otclient.git`

`cd otclient`

3. Checandobranch (optional)
git checkout master

4. Esturtura de pastas

.

├── otclient

└── vcpkg

5. Configurando e buildando.
`mkdir build && cd build`

`cmake -DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake .. --preset linux-release`

`cmake --build linux-release`

Essa ultima etapa pode custar alguns minutos, seja paciente.