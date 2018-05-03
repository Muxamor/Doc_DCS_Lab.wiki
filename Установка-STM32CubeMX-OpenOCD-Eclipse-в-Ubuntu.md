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