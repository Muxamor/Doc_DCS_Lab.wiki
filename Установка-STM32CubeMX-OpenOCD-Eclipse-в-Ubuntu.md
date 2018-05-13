Инструкция описывает процедуру уставноки и первоначальной настройки пакетов STM32CubeMX, OpenOCD, Eclipse, необходимых для программирования микроконтроллеров семейства STM32 под Ubuntu.

## **Установка Eclipse**
Скачиваем последнюю версию Eclipse и переходим в /opt: \
`cd /opt`

Распаковываем Eclipse (подставив актуальное имя): \
` sudo tar xvzf ~/Downloads/eclipse-cpp-oxygen-2-linux-gtk-x86_64.tar.gz`

Устанавливаем права на Eclipse: \
`sudo chmod -R 777 eclipse `


## **Компилятор gcc-arm-none-eabi**
Скачиваем последнюю версию компилятора  [Link 1](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) или [Link2](https://launchpad.net/gcc-arm-embedded)  

Переходим в /opt: \
`cd /opt`

Распаковываваем (подставив актуальное имя): \
`sudo tar xjf ~/Downloads/gcc-arm-none-eabi-7-2017-q4-major-linux.tar.bz2`

Устанавливаем права: \
`sudo chmod -R -w gcc-arm-none-eabi-7-2017-q4-major/`

ВОЗМОЖНО в некоторых случаях понадобиться прописать в переменную окружения PATH каталог bin, где находится файл gcc-arm-none-eabi.

## **Установка STM32CubeMX**
Переходим в каталог /opt и создаем директорию STMicroelectronics и STM32Cube:

    cd /opt
    mkdir STMicroelectronics
    cd /STMicroelectronics
    mkdir STM32Cube

Скачиваем [STM32CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html) и распаковываем в папку Download.\
Запускаем установщик и устанавливаем в /opt/STMicroelectronics/STM32Cube:\
`sudo java -jar SetupSTM32CubeMX-4.24.0.exe `

При возникновении ошибки: 
 > Can't connect to X11 window server

Для исправления данной ошибки подаем комманды:

    unset DISPLAY
    export DISPLAY=:0

При необходимости дополнительно подается:\
`xhost +<ip_addres>`

После исправления ошибки запускаем уставнощик и устанавливаем.

После успешной установки пакета создаем репозиторий для STM32CubeMX:
 
    cd /opt/STMicroelectronics/STM32Cube
    mkdir Repository
    cd /opt

Затем прописываем права:\
`sudo chmod -R 777 STMicroelectronics`

Для работы CubeMX необходима либа lib32ncurses5, устанавливаем данную либу:\

`sudo apt-get install lib32ncurses5`

После этого запускаем `./STM32CubeMX` без установки либы lib32ncurses5 запускается только командой `java -jar STM32CubeMX`\
В запустившейся облочке указываем папку репозитория для STM32CubeMX: `/opt/STMicroelectronics/STM32Cube/Repository`.

## **Создание иконок для Eclipse и STM32CubeMX**
Для eclipse создаем файл с именем: eclipse.desktop (или скачиваем готовый [eclipse.desktop](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/eclipse.desktop)).\
С содержимым:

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

Если не стоит либа lib32ncurses5, то STM32CubeMX не будет запускаться!

## **Установка OpenOCD**
Скачиваем OpenOCD, [неофициальная версия](https://github.com/gnu-mcu-eclipse/openocd/releases) и [официальный версия](http://openocd.org/). Рекомендуется ставить не официальную версию или собрать локально. В Ubuntu можно поставить через: 
`sudo apt-get install openocd`

Скачиваем неофициальную версию и распаковываем в /opt:
`sudo tar xzf ~/Downloads/gnu-mcu-eclipse-openocd-0.10.0-7-20180123-1217-centos64.tgz`

Устанавливаем права:\
`chmod -R 777 /openocd`

Надо разрешить системе работать с ST-Link програматором. Для этого копируем файлы [49-stlinkv2.rules](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/49-stlinkv2.rules) и [49-stlinkv2-1.rules](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/49-stlinkv2-1.rules) в:\
`/etc/udev/rules.d/` TrueSTUDIO выше упомянут

и презапускаем систему. При установке TrueSTUDIO вышеупомянутые файлы добавятся автоматически.

Подключаем ST-Link и запускаем OpenOCD:\
`./openocd -f interface/stlink-v2.cfg -c "transport select hla_swd"  -f target/stm32f1x.cfg`

или:\
`./openocd -f interface/stlink-v2.cfg  -f target/stm32f1x.cfg`

-возможно -c "transport select hla_swd" ничего не дает, нужно проверить!

## **Установка плагинов в Eclipse**
Запустить Eclipse и перейти в окно установки плагинов:\
`Help-> Install New Software`

Устанавливаем плагины как на картинках:
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/install%20GDB%20Hardware%20Debugging.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/InstallNewSoftware.png)

Перезапускаем Eclipse.\
Далее в Eclipse нужно указываем путь до OpenOCD для этого в Eclipse переходим:\
`Windows→Preferences→Run/Debug→OpenOCD`

И прописываем путь до OpenOCD как на рисунке (путь указывается согласно месту установки):\
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/OpenOCD%20path.png)

Для отображения регистров микроконтроллера необходимо убедиться, что уставнолен пакет: GNU ARM C/C++ Packs (Experimented). Произвести настройку данного пакета согласно инструкциям по ссылкам: [Link1](https://gnu-mcu-eclipse.github.io/debug/peripheral-registers/), [Link2](https://gnu-mcu-eclipse.github.io/eclipse/project/assign-device/), [Link3](https://gnu-mcu-eclipse.github.io/plugins/packs-manager/).

