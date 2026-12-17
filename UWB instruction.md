Интерфейс датчиков ЮАРТ, NLink протокол

Мануалы и протоколы:

https://www.nooploop.com/download/



0) Подготовка окружения

    sudo usermod -aG dialout "$USER"

1) Установить NAssistant https://www.nooploop.com/download/

2) Собрать и установить драйвер WCH CH343 с поддержкой Secure Boot

    ```
    cd ~/Downloads

    git clone https://github.com/WCHSoftGroup/ch343ser_linux.git
    
    cd ch343ser_linux
    
    git checkout b5515b91110f30b8c1a7423674c2dc88f1069a29
    
    cd driver
    
    make
    ```

3) Переопределить датчики на этот драйвер.

4) Выставить и подписать роли датчикам (уже готово)

<img width="977" height="101" alt="image" src="https://github.com/user-attachments/assets/556015bc-3999-4d39-b4f8-3f02fece87d5" />

<img width="1002" height="394" alt="image" src="https://github.com/user-attachments/assets/3b67ca64-4ea9-4dd1-aa00-36f5b064c734" />


5) Выставить датчики на полигоне и запустить калибровку (либо выставить координаты вручную)
   А0 - всегда имеет координаты (0; 0; 0). Далее по схеме

<img width="421" height="592" alt="image" src="https://github.com/user-attachments/assets/4e59f7e4-ae0b-4468-b483-cb7a85532b96" />

6) Все работает если изменяются все координаты тэга и расстояния до якорей

<img width="860" height="226" alt="image" src="https://github.com/user-attachments/assets/bba0c433-93ac-46f7-a2c0-12e3081e611d" />

7) Начать запись

<img width="602" height="158" alt="image" src="https://github.com/user-attachments/assets/49b713fe-943b-4e34-b32b-c5e96f6dc493" />

## Проверка работы и видимости датчиков:

<img width="1002" height="401" alt="image" src="https://github.com/user-attachments/assets/ced66599-9868-45ca-9788-5b2bb3ee9c11" />

<img width="1025" height="736" alt="image" src="https://github.com/user-attachments/assets/36b1e2db-daad-47cf-b137-6ebe18aad2ac" />
