Установка и настройка WSL Ubuntu 22.04

Выполнил: Volchukov V.A.
ОС компьютера: Windows 11
Дистрибутив Linux: Ubuntu 22.04 LTS
Версия WSL: WSL 3.0.5.0
Пользователь Linux: volchukov-v-a
Язык программирования: Python
СУБД: PostgreSQL

1. Проверка операционной системы

Перед установкой была проверена версия операционной системы Windows 11.



2. Установка WSL иUbuntu 22.04

Для установки подсистемы Windows для Linux использована команда:

wsl --install -d Ubuntu-22.04

После установки WSL был установлен дистрибутив Ubuntu 22.04 LTS.



3. Создание пользователя Linux и проверка версии Ubuntu

При первом запуске Ubuntu был создан пользователь:

volchukov-v-a

Для проверки использована команда:

whoami

Для получения информации об установленной системе использована команда:

lsb_release -a



4. Обновление системы

    4.1 Выполнено обновление списка пакетов:

    sudo apt update (скришнот 4.1)

    4.2 Выполнено обновление установленных программ:

    sudo apt upgrade -y (скришнот 4.2)



5. Установка Python и инструментов разработки

Для установки Python и необходимых инструментов выполнена команда:

sudo apt install python3 python3-pip python3-venv python3-dev build-essential -y



6. Проверка Python

Проверена версия интерпретатора:

python3 --version

Проверена версия менеджера пакетов:

pip3 --version



7. Проверена версия интерпретатора

python3 -m venv --help

Проверены заголовочные файлы:

dpkg -s python3-dev



8. Проверка компилятора

Проверена установка GCC, G++ и Make:

gcc --version
g++ --version
make --version



9. Проверка выполнения Python-программы

Создан файл hello.py (скришнот 9.1) и запущена тестовая программа Hello World (скришнот 9.2).



10. Настройка виртуального окружения Python

Создано виртуальное окружение:

python3 -m venv .venv
source .venv/bin/activate



11. Установка PostgreSQL

Для установки PostgreSQL использована команда:

sudo apt install postgresql postgresql-contrib -y



12. Проверка PostgreSQL

Проверено состояние службы:

sudo service postgresql status

Проверена версия:

psql --version

Проверена готовность сервера:

pg_isready



13. Подключение к PostgreSQL

Выполнено подключение к серверу:

sudo -u postgres psql

Выполнен SQL-запрос:

SELECT version();



14. Создание тестовой базы данных

Создана база данных test_db, таблица students и добавлена тестовая запись.

CREATE DATABASE test_db;

CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO students (name)
VALUES ('Volchukov V.A.');

SELECT * FROM students;



15. Установка Git

Для управления версиями установлен Git:

sudo apt install git -y

Проверена версия:

git --version



16. Итог

В результате выполнена установка и настройка WSL 3.0.5.0 на компьютере с Windows 11.

В качестве дистрибутива Linux использована Ubuntu 22.04 LTS.

Создан пользователь volchukov-v-a.

Установлены и проверены:

Python 3;

pip;

venv;

Python development headers;

GCC и G++;

Make;

PostgreSQL;

Git.

Работоспособность Python подтверждена запуском тестовой программы. Работоспособность PostgreSQL подтверждена подключением к серверу, созданием тестовой базы данных и выполнением SQL-запросов.

Все этапы установки и настройки подтверждены собственными скриншотами.
