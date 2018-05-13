Для создания проекта на основе Makefile необходимо запустить STM32CubeMX и создать проект согласно [инструкции](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/STM32CubeMX_Makefile_project.pdf).

**Важно!** На 22.04.18 CubeMX создает make файл не корректно. Необходимо в make файле удалить дублирование путей к файлам проекта. Также при выборе билиоте LL необходимо поправить ссылки, поскольку иногда идут ссылки на HAL. [Показано где исправлять.](https://youtu.be/gl7F6UAdZJY?t=8m58s)

Импортируем созданный проект в Eclipse:\
`File→ New...→ Makefile Project with Existing Code`

Заходим в настройки проекта ПКМ, выбираем Properties и в открывшемся окне:

## **Настраиваем отображение регистров MCU**
Для отображения регистров MCU переходим:\
 `C/C++ Build→ Setings→ Devices`

и выбираем MCU для которого создан проект.
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/show%20registers%20MCU.png)

## **Прописываем пути**
Для прописывания путей к инклудникам переходим:\
`С/C++ General→ Paths and Symbols`

на вкладке Includes нажимаем кнопку Add и добавляем последовательно все пути к инклудникам проекта. При добавлении обязательно отмечаем галочками “Добавить во все конфигурации” и “Добавить для всех языков”.\
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Add%20inc%20path.png)

Должно получиться вот так:
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/add%20Path%20and%20Symbols.png)

## **Отладка GDB**
Для отладки можно воспользоваться двумя вариантами, GDB Hardware Debugging или GDB OpenOCD Debugging.

## **GDB Hardware Debugging**
Открываем окно натсройки отладки:

`Run→ Debug configurations…`

Выбираем пункт **GDB Hardware Debugging**, добавляем новую конфигурацию и настраиваем согласно рисункам:
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20GDB%20Hardware%201%20.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20GDB%20Hardware%202.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20GDB%20Hardware%203.png)

Затем, для того чтобы запустить Debugging в Eclipse, необходимо в камандной строке Ubuntu запустить OpenOCD:

`./openocd -f interface/stlink-v2.cfg  -f target/stm32f1x.cfg`

После этого можно запускать отладку в Eclipse.
Также можно создать конфигурацию без заливки прошивки во Flash прописав только:

    monitor reset halt
    file /project_path/Test_make_STM32F103.elf

## **GDB OpenOCD Debugging**
Открываем окно натсройки отладки:

`Run→ Debug configurations…`

Выбираем пункт **GDB OpenOCD Debugging**, добавляем новую конфигурацию и настраиваем согласно рисункам:
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20OpenOCD%20%20Hardware%201.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20OpenOCD%20%20Hardware%202.png)
![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20OpenOCD%20%20Hardware%203.png)

**Для справки!** Приведенный выше рисунок генерирует следующую последовательность команд, отправляемых в GDB:

    monitor reset init
    monitor halt
    ……
    monitor arm semihosting enable
    symbol-file “/…../build/Test_make_STM32F103.elf”
    load “/…../build/Test_make_STM32F103.elf”
    monitor reset halt
    monitor halt
    ……
    tbreak main
    continue 

![](https://github.com/Muxamor/Doc_DCS_Lab/blob/master/Wiki_Image/Setup%20OpenOCD%20%20Hardware%204.png)

Подключаем ST-Link и запускаем процесс дебага в Eclipse.

Предпочтительней для отладки использовать GDB OpenOCD Debugging.

## **Семихостинг**
**Не пробовал!** Семихостинг выводит `printf("Some Debug Data\r\n")` в консоль OpenOCD с помощью JTAG, наличие `\r\n` в конце обязательно, т.к. иначе данные где-то буферизуются и не выводятся на экран. Для этого в опции линкера в Make-файле надо добавить:\
`-specs=nosys.specs -specs=nano.specs -specs=rdimon.specs -lc -lrdimon`

Для корректного вывода float в `printf/sprintf` добавить ключ:\
`LDFLAGS += -u _printf_float`

В `Initialization Commands` на вкладке `Startup` в параметрах конфигурации отладки GDB OpenOCD Debugging в Eclipse добавить:\
`monitor arm semihosting enable`


## **Links**

[Полезное 1](http://we.easyelectronics.ru/CADSoft/ubuntu-eclipse-code-sourcery-openocd-j-link-arm-ili-bystryy-start-dlya-somnevayuschihsya.html)\
[Полезное 2](http://we.easyelectronics.ru/vlbuel/ubuntu-pinboard-ii-stm32.html)\
[Полезное 3](http://we.easyelectronics.ru/STM32/stm32cubemx-start-code-eclipse-bystryy-start-otladka-v-eclipse-cherez-st-link-discovery.html)
