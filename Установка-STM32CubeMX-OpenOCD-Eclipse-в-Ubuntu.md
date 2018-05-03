Инструкция описывает процедуру уставноки и первоначальной настройки пакетов STM32CubeMX, OpenOCD, Eclipse необходимых для программирования микроконтроллеров семейства STM32 под Ubuntu.

**Установка Eclipse**
***
Скачиваем последнюю версию Eclipse\
переходим в /opt:

`cd /opt`

распоковываем eclipse (подставив актуальное имя):

` sudo tar xvzf ~/Downloads/eclipse-cpp-oxygen-2-linux-gtk-x86_64.tar.gz`

уставновить права на eclipse:

`sudo chmod -R 777 eclipse `


**Компилятор gcc-arm-none-eabi**
***
скачиваем последнюю версию компилятора  [Link 1](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) или [Link2](https://launchpad.net/gcc-arm-embedded)   \

переходим в /opt:\
cd /opt

распоковываваем (подставив актуальное имя):
sudo tar xjf ~/Downloads/gcc-arm-none-eabi-7-2017-q4-major-linux.tar.bz2

устанвлаиваем права 
sudo chmod -R -w gcc-arm-none-eabi-7-2017-q4-major/

ВОЗМОЖНО НУЖНО СДЕЛАТЬ: Каталог bin, где находится файл gcc-arm-none-eabi нужно просписать в переменнуюокружения PATH
