**Microsoft Visual Studio 2022**
**1. Download/install software necessarios.**

[Git](https://git-scm.com/download/win)

[Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (Compiller)

[vcpkg](https://github.com/Microsoft/vcpkg) (Gerenciador de pacotes)

**2. Configurando VCPKG**
Lembre-se de seguir os passos corretamente, Visite em caso de duvidas [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start). Execute o seguinte comando no powershell

`git clone https://github.com/Microsoft/vcpkg`

`cd vcpkg`

`.\bootstrap-vcpkg.bat`

`.\vcpkg integrate install`

**3. Baixe o código fonte**

`git clone --recursive https://github.com/mehah/otclient.git`

**4. Instalando as libs**
As libs serão instalada automaticamente no proximo passo.

**5. Build**
Open vc17/otclient.vcxproj.

Escolhe a configuração de compilação(Release e x64).

**Compile usando F7.**