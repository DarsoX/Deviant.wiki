# Deviant
_Модуль, позволяющий обращаться к Deviant Api который позволяет добавлять в вашего бота ВК новый функционал_

# Установка модуля:

* Bash: `pip install deviant`

* Pythonanywhere: `pip3 install --user deviant`

* Requirements.txt: `deviant == 0.0.3`



***
## Пример использования Doken:
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')
dev.apps_get(1) 
~~~
Doken можно получить тут: https://vk.com/app7440630

## Пример использования Token:
~~~python
from deviant import Deviant

dev = Deviant(token = 'Ваш Token')
dev.apps_get(1) 
~~~
Token можно получить тут: https://vkhost.github.io/



# Методы:
## Получение наборов стикеров юзера:
* Метод: stickers_get(user_id)
* Описание: Получение стикеров пользователя в вк.
* Параметры: _user_id_ - ID пользователя вконтакте.
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.stickers_get(1)
print(deviant_info)

deviant - Массив с результатом.
--|count - Количество наборов у пользователя.`
--|count_max - Всего наборов в вк.`
--|stickers - Массив с наборами пользователя.
----| name - Название стикер-пака.
----| price - Стоимость набора
----| id - ID набора.
~~~