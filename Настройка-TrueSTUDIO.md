Если после запуска TrueSTUDIO не отображаются иконки в верхнем бар, следует:
В файле TrueSTUDIO.ini дописать:
--launcher.GTK_version
2

Целиком:
-startup
plugins/org.eclipse.equinox.launcher_1.3.200.v20160318-1642.jar
--launcher.GTK_version
2
--launcher.library
plugins/org.eclipse.equinox.launcher.gtk.linux.x86_64_1.1.400.v20160518-1444
-name
Atollic TrueSTUDIO for STM32
--launcher.defaultAction
openFile
-vmargs
-Xms40m
-Xmx2048m
-Dorg.eclipse.swt.internal.carbon.smallFonts
-Dosgi.instance.area.default=@user.home/Atollic/TrueSTUDIO/STM32_workspace_9.0

В
C/C++ Build/Setting/Build Steps/Post-build step
убрать .exe перед arm-atollic-eabi-objcopy


