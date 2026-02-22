# Домашнее задание к занятию "Работа с данными (DDL/DML)" - Кучин Виталий



### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1
1) Создаём docker-compose.yml файл и размещаем егшо в локальной папке ./mysql-dev.     
2) Запускаем команду docker compose up -d и создаём контейнер  
3) Проверяем работу контеёнера docker compose ps и docker compose logs -f  
4) Покдлючимся к mysql в контейнере docker exec -it mysql_dev mysql -uroot -proot123  
5) Создаём пользователя sys_temp.  
6) Выводим на экран список пользователей.  
7) Задаём все права пользователю sys_temp.  
8) Выведем на экран список прав пользователя sys_temp.  
9) Переподключимся под пользователем sys_temp.  
10) Скачиваем базу данных sakilla.  
11) Импортируем базу.
12) Отображаем список таблиц в консоли и на диаграмме в DBeaver.  


Скриншоты.  
![Задание 1. Скриншот 1](screenshots/scr1_1.png)  
![Задание 1. Скриншот 2](screenshots/scr1_2.png)  
![Задание 1. Скриншот 3](screenshots/scr1_3.png)  
![Задание 1. Скриншот 4](screenshots/scr1_4.png)  
![Задание 1. Скриншот 5](screenshots/scr1_5.png)  
![Задание 1. Скриншот 6](screenshots/scr1_6.png)  
![Задание 1. Скриншот 7](screenshots/scr1_7.png)  
![Задание 1. Скриншот 8](screenshots/scr1_8.png)  
![Задание 1. Скриншот 9](screenshots/scr1_9.png)  
![Задание 1. Скриншот 10](screenshots/scr1_10.png)  
![Задание 1. Скриншот 11](screenshots/scr1_11.png)  
![Задание 1. Скриншот 12](screenshots/scr1_12.png)  






### Задание 2

1) Выводим таблицу с именами таблиц и первичных ключей с помощью команды
SELECT TABLE_NAME as 'Table name', COLUMN_NAME as 'Primary key' FROM information_schema.KEY_COLUMN_USAGE WHERE TABLE_SCHEMA='sakila' AND CONSTRAINT_NAME='PRIMARY' ORDER BY TABLE_NAME;

![Задание 2. Скриншот 1](screenshots/scr2_1.png)  


### Задание 3*

1) Выйдем из сеанса  и переподключимся под root.  docker exec -it mysql_dev mysql -uroot -proot123
2) Отзовем отдельные права на sakila.  
   REVOKE INSERT, UPDATE, DELETE ON sakila.* FROM 'sys_temp'@'%';
   FLUSH PRIVILEGES;  
3) Так как пользователю sys_temp ранее были даны все права ALL PRIVILEGES,то они глобально действуют и это плохо.
4) Отменим их. Для этого нужно установить системную переменную в "ON"   SET PERSIST partial_revokes=ON .  
5) Теперь отзовём права часть прав REVOKE INSERT, UPDATE, DELETE ON sakila.* FROM 'sys_temp'@'%';  
6) Проверяем SHOW GRANTS FOR 'sys_temp'@'%';  


![Задание 3. Скриншот 1](screenshots/scr3_1.png)  
![Задание 3. Скриншот 2](screenshots/scr3_2.png)  
![Задание 3. Скриншот 3](screenshots/scr3_3.png)  
![Задание 3. Скриншот 4](screenshots/scr3_4.png)  
