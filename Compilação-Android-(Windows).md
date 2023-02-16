Android Studio com vcpkg
1. Download/install dos softwares necessarios
Para compilar no android você vai precisar:

[Git](https://git-scm.com/download/win)

[Android Studio](https://developer.android.com/studio) (Compilador)

[vcpkg](https://github.com/Microsoft/vcpkg) (Gerenciador de pacotes)

[Android Library](https://drive.google.com/file/d/1Uk-EnQG9svz_5YfuiMAGIViJsnDFttRy/view) (Dependencias)

2. Configurando o VPKG

Lembre-se de seguir os passos corretamente, Visite em caso de duvidas [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start).
Execute o seguinte comando no powershell

`git clone https://github.com/Microsoft/vcpkg`

`cd vcpkg`

`.\bootstrap-vcpkg.bat`

`.\vcpkg integrate install`

3. Faça o download do código fonte e instale as dependencias com cpkg

`git clone --recursive https://github.com/mehah/otclient.git`

`vcpkg install`

4. Copie as libs do android

extraia os arquivos de lib do android no caminho > `android/app/libs folder.`

5. Copie a pasta data.zip para a pasta de assets do android

Crie o data.zip e ele deve conter um arquivo lua init.lua, e então adicione a pasta data configurada android/app/src/main/assets.

6. Criando as variaveis de ambiente:

ANDROID_NDK_HOME Precisa apontar para o a Pasta NDK (Ex.: C:\Users\Administrator\AppData\Local\Android\Sdk\ndk\25.1.8937393).

Exemplo Comando `ANDROID_NDK_HOME  C:\Users\Administrator\AppData\Local\Android\Sdk\ndk\25.1.8937393`

VCPKG_ROOT precisa apontar para a pasta do VCPKG

7. Compilando

Abra o android studio, Click em abrir projeto e selecione a pasta otclient/android .

Espere o android studio baixar as dependências.

8. Testando

Crie um emulador no android studio ou conecete seu celular com um usb.

Agora clique no botçao de jogar ou use Shift+F10 para rodar o projeto.