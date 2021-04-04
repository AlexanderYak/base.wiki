**opensmile-python** установка и применение в среде Ubuntu

1. Первоначально создать отдельную папку для работы с openSmile.
2. Во избежание "перекрытия" библиотек целесообразно в этой папке создать собственное виртуальное окружение ([Создание виртуального окружения](https://github.com/AlexanderYak/base/wiki/Virtual-environment:-creation,-activation,-deactivation-(for-Ubuntu))). Название этого виртуального окружения лучше давать короткое :). Например: /home/d7opxu/openSmile/


3. Установить sox (http://sox.sourceforge.net/) через apt (в отдельном терминале, т.к. sox надо устанавливать в самом Ubuntu):

       $ sudo apt install sox

4. Запустить виртуальное окружение. Для этого