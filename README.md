@echo off
title Herramienta de Soporte Tecnico
color 0A

:menu
cls
echo ==========================================
echo       MANTENIMIENTO DEL SISTEMA
echo ==========================================
echo.
echo Selecciona la tarea que deseas realizar:
echo.
echo 1. Limpiar cache de DNS (Mejorar red)
echo 2. Limpiar archivos temporales (Liberar espacio)
echo 3. Ejecutar ambas limpiezas
echo 4. Salir
echo.
set /p opcion=Escribe el numero de tu eleccion (1-4): 

if "%opcion%"=="1" goto dns
if "%opcion%"=="2" goto temp
if "%opcion%"=="3" goto ambas
if "%opcion%"=="4" goto fin

:: Si el usuario escribe algo inválido, vuelve al menú
goto menu

:dns
echo.
echo [Iniciando] Limpiando cache de DNS...
ipconfig /flushdns
echo [Completado] Red optimizada.
pause
goto menu

:temp
echo.
echo [Iniciando] Borrando archivos temporales...
del /q /f /s %temp%\*
echo [Completado] Espacio liberado.
pause
goto menu

:ambas
echo.
echo [Iniciando] Limpieza total del sistema...
ipconfig /flushdns
del /q /f /s %temp%\*
echo [Completado] Sistema optimizado al maximo.
pause
goto menu

:fin
echo.
echo Gracias por usar la herramienta.
pause
exit
