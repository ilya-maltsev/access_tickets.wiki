# Пример установки плагина для сборки Bitnami Redmine 3.4.3 в ОС Windows

1. Перейдем по ссылке https://bitnami.com/stack/redmine/installer и скачаем последнюю версию сборки Redmime от Bitnami (в зависимости от номера версии необходимо указывать определенные имена каталогов, в том числе при выполнении команд):
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami1.jpg)

2. Запускаем установочный файл и выбираем язык установки:

![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami2.jpg)

3. Дальнейший процесс установки заключается в основном на нажатии кнопки "Далее" с выборочным изменением не критичных параметров:
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami3.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami4.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami5.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami6.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami7.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami8.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami9.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami10.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami11.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami12.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami13.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami14.jpg)
4. После завершения установки необходимо убедиться, что все сервисы Redmine установлены и работают:
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami15.jpg)

5. Распаковываем скрипты плагина в папку C:\Bitnami\redmine-3.4.3-1\apps\redmine\htdocs\plugins\access_tickets :
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami17.jpg)
6. Добавляем в значение переменной PATH путь к каталогу с интерпретатором Ruby:
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami18.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami19.jpg)
7. Выполняем в командной строке:
```sh
cd c:\Bitnami\redmine-3.4.3-1\apps\redmine\htdocs
c:\Bitnami\redmine-3.4.3-1\ruby\bin\ruby.exe c:\Bitnami\redmine-3.4.3-1\ruby\bin\bundle exec rake redmine:plugins:migrate name=access_tickets RAILS_ENV=production
```
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami20.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami21.jpg)
8. Путем запуска C:\Bitnami\redmine-3.4.3-1\manager-windows.exe и перехода на вкладку "Manage Servers" выполняем перезапуск сервисов Redmine с помощью нажатия на кнопку "Restart All":
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami22.jpg)
9. Открываем домашнюю страницу Redmine в браузере по ссылке http://127.0.0.1:81/redmine/ и переходим на страницу "Администрирование":
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami23.jpg)

10. Далее переходим на страницу "Модули":

![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami24.jpg)

11. И нажимаем на ссылку "Настроить" в строке плагина "Access tickets":

![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami26.jpg)
12. После нажатия на кнопку "Применить" будут созданы проект, трекеры, настраиваемые поля, статусы задач и группы пользователей необходимые для корректной работы плагина:
![](https://github.com/iymaltsev/access_tickets/blob/images/bitnami27.jpg)

13. Для корректной работы плагина необходимо создать пользователей Redmine, для которых будет вестись учет доступа, а также предоставлена возможность участия в процессе согласования и отзыва доступа к ресурсам, например:
![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision2.jpg)

14. Для корректной работы плагина необходимо создать группы пользователей, в соответствии со штатным расписанием и включить в них соответствующих пользователей, например:
![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision3.jpg)
![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision4.jpg)

15.Для корректной работы плагина  необходимо перейти по ссылке /redmine/settings/plugin/access_tickets и далее во вкладке «Руководители подразделений» выбрать руководителя(-ей) для каждого из подразделений, например:

![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision5.jpg)

Руководители групп могут просматривать наличие доступа работников, состоящих в соответствующих группах, и формировать шаблоны доступа для своего подразделения (в полной версии плагина).
Группы пользователей, для который установлены руководители, будут доступны для выбора в меню "Доступен для групп" при редактировании ресурса


16. Для корректной работы плагина  необходимо перейти по ссылке /redmine/access_tickets/resources_list ("Перечень ресурсов" в главном меню) и сформировать перечень ресурсов, например:

![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision7.jpg)

Для добавления нового ресурса в перечень, необходимо ввести его название в соответствующее поле и нажать кнопку «Добавить ресурс».
Для редактирования ресурса необходимо нажать на иконку «Карандаш» в поле «Действия» соответствующей строки таблицы перечня ресурсов. После чего будет отображена следующая форма изменения информации о ресурсе:

![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision8.jpg)

Для добавления новой роли для данного ресурса необходимо ввести ее название в поле «Название роли» и нажать кнопку добавить.

Для изменения названия роли необходимо выбрать соответствующую роль отредактировать ее название в поле «Название роли» и нажать кнопку «Изменить».

Пользователи, указанные в атрибуте «Владельцы» получают права согласовывать доступ в задачах с трекером «Подключение доступа», а также отзывать доступ в задачах с трекером «Отключение доступа».

Пользователи, указанные в атрибуте «Управляющие» получают права проставлять отметку об отключении или предоставлении доступа в задачах с трекером «Подключение доступа», «Отключение доступа».

Пользователи, состоящие в группах, указанных в атрибуте «Доступен для групп», смогут выбрать данный ресурс при заполнении запроса доступа в задачах с трекером «Подключение доступа».

Для учета доступа к различным экземплярам одного и того же информационного ресурса необходимо установить следующие атрибуты:

«Имеет экземпляры» - «Да» 

«Имеет IP-адрес» - «Да»

Для добавления экземпляров ресурса необходимо ввести их название и IP-адрес в соответствующие поля и нажать кнопку «+», например:

![](https://github.com/iymaltsev/access_tickets/blob/demo/manual/full_verision9.jpg)

Дальнейшую настройку плагина производим в соответствии с [Руководством пользователя](https://github.com/iymaltsev/access_tickets/wiki/%D0%A0%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F)