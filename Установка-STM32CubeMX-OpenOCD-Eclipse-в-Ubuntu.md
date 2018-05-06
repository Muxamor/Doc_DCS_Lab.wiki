Инструкция описывает процедуру уставноки и первоначальной настройки пакетов STM32CubeMX, OpenOCD, Eclipse необходимых для программирования микроконтроллеров семейства STM32 под Ubuntu.


## **Установка Eclipse**
Скачиваем последнюю версию Eclipse\
переходим в /opt:\
`cd /opt`

распоковываем eclipse (подставив актуальное имя):\
` sudo tar xvzf ~/Downloads/eclipse-cpp-oxygen-2-linux-gtk-x86_64.tar.gz`

уставновить права на eclipse:\
`sudo chmod -R 777 eclipse `


## **Компилятор gcc-arm-none-eabi**
Скачиваем последнюю версию компилятора  [Link 1](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) или [Link2](https://launchpad.net/gcc-arm-embedded)  

переходим в /opt:\
`cd /opt`

распоковываваем (подставив актуальное имя):\
`sudo tar xjf ~/Downloads/gcc-arm-none-eabi-7-2017-q4-major-linux.tar.bz2`

устанвлаиваем права:\
`sudo chmod -R -w gcc-arm-none-eabi-7-2017-q4-major/`

ВОЗМОЖНО в некоторых случаях понадобиться прописать каталог bin, где находится файл gcc-arm-none-eabi нужно просписать в переменнуюокружения PATH.

## **Устанвока STM32CubeMX**
Переходим в каталог /opt и создаем директорию STMicroelectronics и STM32Cube:

    cd /opt
    mkdir STMicroelectronics
    cd /STMicroelectronics
    mkdir STM32Cube

Скачиваем [STM32CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html) и распоковываем в папку Download.\
Запускаем установщик и устанавливаем в /opt/STMicroelectronics/STM32Cube:\
`sudo java -jar SetupSTM32CubeMX-4.24.0.exe `

При возниконовнеии ошибки: 
 > Can't connect to X11 window server

Для исправления данной ошибки подаем комманды:

    unset DISPLAY
    export DISPLAY=:0

при необходимости дополнительно подается:\
`xhost +<ip_addres>`

После исправления ошибки запускаем уставнощий и устаналвиваем.

После успешной установки пакета создаем репозиторий для STM32CubeMX:
 
    cd /opt/STMicroelectronics/STM32Cube
    mkdir Repository
    cd /opt

Затем прописываем права:\
`sudo chmod -R 777 STMicroelectronics`

для работы CubeMX необходима либа lib32ncurses5, устанавливаем даннулю либу:\

`sudo apt-get install lib32ncurses5`

После этого запускаем `./STM32CubeMX` без установики либы lib32ncurses5 запускается только коммандой `java -jar STM32CubeMX`\
В запуствшейся облочки указываем папку репозитория для STM32CubeMX: `/opt/STMicroelectronics/STM32Cube/Repository`.

## **Создание иконок для Eclipse и STM32CubeMX**
Для eclipse создаем файл  с именме: eclipse.desktop (или скачиваем готовый [eclipse.desktop](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/eclipse.desktop)).\
С содержимым:\

    [Desktop Entry]
    Name= Eclipse OXYGEN IDE for C/C++ Developres
    Comment=Eclipse OXYGEN IDE for C/C++ Developres
    GenericName=Eclipse
    Exec=/opt/eclipse/eclipse %F
    Icon=/opt/eclipse/icon.xpm
    Path=/opt/eclipse/
    Terminal=false
    StartupNotify=true
    Type=Application
    Categories=Development

Для STM32CubeMX создаем файл с именем: STM32CubeMX.desktop (или скачиваем готовый [STM32CubeMX.desktop](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/STM32CubeMX.desktop)).\
C содержимым: 

    [Desktop Entry]
    Name= STM32CubeMX initialization code generator v4.24.0
    Comment=STM32CubeMX initialization code generator v4.24.0
    GenericName=STM32CubeMX
    Exec=/opt/STMicroelectronics/STM32Cube/STM32CubeMX/STM32CubeMX %F
    Icon=/opt/STMicroelectronics/STM32Cube/STM32CubeMX/help/STM32CubeMX.ico
    Path=/opt/STMicroelectronics/STM32Cube/STM32CubeMX
    Terminal=false
    StartupNotify=true
    Type=Application
    Categories=Development

Файлы копируются в:\
`/usr/share/applications`

Если не стоит  либа lib32ncurses5 то STM32CubeMX не будет запускаться!

## **Установка OpenOCD**
Скачиваем OpenOCD, [не официальная версия](https://github.com/gnu-mcu-eclipse/openocd/releases) и [официальный версия](http://openocd.org/). Рекомендуеться ставить не офиуиальную версию или собрать локально. В Ubuntu  модно посатвить через: 
`sudo apt-get install openocd`

Скаиваем не официальную версию и распоквываем в /opt:
`sudo tar xzf ~/Downloads/gnu-mcu-eclipse-openocd-0.10.0-7-20180123-1217-centos64.tgz`

устанавливаем права:\
`chmod -R 777 /openocd`

подключаем ST-Link и запускаем OpenOCD:\
`./openocd -f interface/stlink-v2.cfg -c "transport select hla_swd"  -f target/stm32f1x.cfg`

или:\
`./openocd -f interface/stlink-v2.cfg  -f target/stm32f1x.cfg`

-возможно -c "transport select hla_swd"  ничего не дает, нужно проверить!

## **Установка плагинов в Eclipse**
Запустить Eclipse и перейти в окно установки плагинов:\
`Help-> Install New Software`

Установливаем плагины как на картинках:
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/install%20GDB%20Hardware%20Debugging.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/InstallNewSoftware.png)

Перезапускаем Eclipse.\
Далее в Eclipse нужно указываем путь до OpenOCD для этого в Eclipse переходим:\
`Windows→Preferences→Run/Debug→OpenOCD`

И прописваем путь до OpenOCD как на рисунке (пут указывается согласно месту установки):\
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/OpenOCD%20path.png)

Для отображения регистров микроконтроллера убедиться что уставнолен пакет: GNU ARM C/C++ Packs (Experimented). Произвести настройку данного пакета согл инструкция по ссылкам: [Link1](https://gnu-mcu-eclipse.github.io/debug/peripheral-registers/), [Link2](https://gnu-mcu-eclipse.github.io/eclipse/project/assign-device/), [Link3](https://gnu-mcu-eclipse.github.io/plugins/packs-manager/).

