# Deviant
_Модуль, позволяющий обращаться к Deviant Api который позволяет добавлять в вашего бота ВК новый функционал_

* Язык: Python
* Разработчик: [DarsoX](https://vk.com/darsox)
* Модуль: [Pypi](https://pypi.org/project/deviant/)
* Поддержать автора: Z565980380935
***
![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken")  - Требуется Doken или Token

> 1. [Установка модуля](#setup)
>> 2. [Doken](#setup)
>> 3. [Token](#setup)
> 4. [StickersGet](#StickersGet) - Получение наборов стикеров юзера ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken")
> 5. [StickersInfoGet](#StickersInfoGet) - Получение информации о стикере ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken")
> 6. [StickersFullGet](#StickersFullGet ) - Получение наборов стикеров юзера 〔 Детально 〕 ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken")
> 7. [SystemInfo](#SystemInfo) - Получение информации о номере телефона, почте и 2FA по токену. ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken")
> 8. [AppsGet](#AppsGet) - Получение информации о приложениях пользователя вк
> 9. [GroupsGet](#GroupsGet) - Получение информации о группах пользователя вк
> 10. [BalaYandex](#BalaYandex) - Балабоба от яндекса
> 11. [TranslatorEmj](#TranslatorEmj) - Переводчик текста в эмоджи
> 12. [KeyGenerator](#KeyGenerator)- Генератор ключей
> 13. [GetChatsLink](#GetChatsLink) - Получает ссылку на чат и информацию по нем. 〔 https://vk.com/slikkness 〕
> 14. [GetTesterInfo](#GetTesterInfo) - Получение карточки тестировщика пользователя.
> 15. [Ping](#Ping ) - Получение скорости отклика сервера Вк и Deviant Api.
> 16. [GetWhatAnime](#GetWhatAnime) - Поиск аниме по скриншоту.
> 17. [GetGroupsSubscription](#GetGroupsSubscription) - Поиск общих подписок. ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") 
> 18. [GetStickersGift](#GetStickersGift) - Получает подаренные стикеры и пользователей. ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") 


***

# <a name="setup"></a> Установка модуля:

* Bash: `pip install deviant`

* Pythonanywhere: `pip3 install --user deviant`

* Requirements.txt: `deviant == 1.2.0`



***
## <a name="Doken"></a> Пример использования Doken:
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')
dev.apps_get(1) 
~~~
Doken можно получить тут: https://vk.com/app7440630

## <a name="Token"></a> Пример использования Token:
~~~python
from deviant import Deviant

dev = Deviant(token = 'Ваш Token')
dev.apps_get(1) 
~~~
Token можно получить тут: https://vkhost.github.io/

***

## ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") <a name="StickersGet"></a> StickersGet (Получение наборов стикеров юзера): 
* Метод: stickers_get(user_id)
* Описание: Получение стикеров пользователя в вк.
* Параметры: _user_id_ - ID пользователя вконтакте.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.stickers_get(1)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|count - Количество наборов у пользователя.
----|count_max - Всего наборов в вк.
----|stickers - Массив с наборами пользователя.
------|name - Название стикер-пака.
------|price - Стоимость набора
------|id - ID набора.
----|rub - Общая цена наборов в рублях.
----|uah- Общая цена наборов  в гривне.
----|cost- Общая цена наборов  в голосах.
~~~


***

## ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") <a name="StickersFullGet"></a> StickersFullGet (Получение наборов стикеров юзера 〔 Детально 〕):
* Метод: stickers_full_get(user_id,type)
* Описание: Получение стикеров пользователя в вк детальней, чем метод "StickersGet".
* Параметр 1: _user_id_ - ID пользователя вконтакте.
* Параметр 2: _type_ - число от 1 до 11.

> 1. Возвращает все стили и стикеры.
> 2. Возвращает только платные стикеры.
> 3. Возвращает только платные стили.
> 4. Возвращает только бесплатные стикеры.
> 5. Возвращает только бесплатные стили.
> 6. Возвращает ВСЕ (Кроме анимированных 7-10).
> 7. Возвращает все анимированные стикеры и стили.
> 8. Возвращает все анимированные бесплатные стикеры и стили.
> 9. Возвращает все анимированные стили.
> 10. Возвращает только анимированные бесплатные стили.
> 11. Возвращает ВСЕ (Кроме обычных наборов 1-5)

* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.stickers_full_get(1,1)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|count - Массив с количествами.
------|count_user_all - Количество Стикеров и Стилей пользователя.
------|count_max - Количество Стикеров и Стилей в ВК.
------|count_style- Количество стилей Пользователя.
------|count_pack - Количество паков Пользователя.
------|count_don_pack - Количество платных паков Пользователя.
------|count_don_style - Количество платных стилей Пользователя.
------|count_animation_all - Количество всех анимированных стилей и стикеров.
------|count_animation_pack - Количество анимированных стикеров.
------|count_don_animation_pack - Количество платных анимированных стикеров.
------|count_animation_style - Количество анимированных стилей.
------|count_don_animation_style - Количество платных анимированных стилей.
----|price - Массив с стоимостью.
------|price_all_rub - Все стикеры и стили в рублях.
------|price_all_vote- Все стикеры и стили в голосах.
------|price_pack_rub - Все стикеры в рублях.
------|price_pack_vote - Все стикеры в голосах.
------|price_style_rub - Все стили в рублях.
------|price_style_vote - Все стили в голосах.
------|price_animation_pack_rub - Все анимированные стикеры в рублях.
------|price_animation_pack_vote - Все анимированные стикеры в голосах вк.
------|price_animation_style_rub - Все анимированные стили в рублях.
------|price_animation_style_vote - Все анимированные стили в голосах вк.
----|sticker = Массив с категориями стикеров.
------|sticker_all - Массив со всеми наборами стикеров и стилями пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|style - является ли набор стилем.
--------|animation - Анимированный набор или нет.
------|sticker_user_don - Массив со всеми платными наборами пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|sticker_user_free - Массив со всеми бесплатными наборами пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|style_user_don - Массив со всеми платными стилями пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|style_user_free - Массив со всеми бесплатными стилями пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|pack_user_don_animation - Массив со всеми платными анимированными стикерами пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|pack_user_free_animation - Массив со всеми бесплатными анимированными стикерами пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|style_user_don_animation - Массив со всеми платными анимированными стилями пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
------|style_user_free_animation - Массив со всеми бесплатными анимированными стилями пользователя.
--------|id - ID набора.
--------|name - Название набора.
--------|price - Цена в голосах.
--------|rub - Цена в рублях.
--------|animation - Анимированный набор или нет.
----|info_status - Массив с информацией коллекционера.
--------|love_author - Любимый автор наборов стикеров.
--------|precent - Процент собранных стикеров.
--------|status - Статус коллекционера стикеров (От Deviant).
~~~




***

## ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") <a name="StickersInfoGet"></a> StickersInfoGet (Получение информации о стикере):
* Метод: stickers_info_get(sticker_id)
* Описание: Получает информацию о стикере.
* Параметры: _sticker_id_ - ID стикера вконтакте.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.stickers_get(66)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|sticker_pack - Массив с информацией о наборе стикера.
------|id - ID набора.
------|name - Название набора.
------|description - Описание набора.
------|author - Автор набора.
------|stikers - Количество стикеров в наборе.
------|value - Массив с информацией о покупке набора.
--------|purchase - Тип покупки.
--------|golos - Цена в голосах.
--------|rub- Цена в рублях.
----|sticker_info - Массив с информацией о стикере.
------|id - ID стикера.
------|tag - Ключевые слова стикера.
~~~

***

## ![alt tag](https://github.com/DarsoX/Deviant/blob/main/DOKEN.png "Требуется Token/Doken") <a name="SystemInfo"></a> SystemInfo (Получение информации о номере телефона, почте и 2FA по токену.):
* Метод: get_system_info()
* Описание: Получает информации о номере телефона, почте и 2FA по токену пользователя.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.get_system_info()
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|2FA - Включена ли 2FA авторизация.
----|phone - Привязанный номер телефона к странице.
----|email - Привязанный email к странице.
----|ping_vk - Время ответа сервера Вк.
----|ping_deviant - Время ответа сервера Deviant.
~~~


***

## <a name="AppsGet"></a> AppsGet (Получение информации о приложениях пользователя вк):
* Метод: apps_get(user_id)
* Описание: Получает информацию о приложениях которые создал пользователь в вк.
* Параметры: _user_id_ - ID пользователя вконтакте.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.apps_get(66)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|count - Количество приложений пользователя.
----|apps - Массив с приложениями.
------|name - Название приложения.
------|users - Количество пользователей приложения.
------|id - ID приложения в вк.
~~~



***

## <a name="GroupsGet"></a> GroupsGet (Получение информации о группах пользователя вк):
* Метод: groups_get(user_id)
* Описание: Получает информацию о группах которые создал пользователь в вк.
* Параметры: _user_id_ - ID пользователя вконтакте.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.groups_get(1)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|count - Количество групп пользователя.
----|groups - Массив с приложениями.
------|name - Название группы.
------|member - Количество участников группы.
------|id - ID группы в вк.
------|verified - Верификация группы.
~~~

***

## <a name="BalaYandex"></a> BalaYandex (Балабоба от яндекса):
* Метод: balayandex_get(text,style)
* Описание: Функционал Балабоба от яндекса - генерирует текст за заданным предложением.
* Параметр 1: _text_ - Ваше предложение, слово на которое должен запустится генератор.
* Параметр 2: _style_ - Индекс стиля от 0 до 11. (Параметр не обязательный, если не указать будет "Без стиля")
> 0. Без стиля (По стандарту) 
> 1. Теория заговора
> 2. ТВ-Репортажи
> 3. Тосты
> 4. Пацанские цитаты
> 5. Рекламные слоганы
> 6. Короткие истории
> 7. Подписи в инсту
> 8. Википедия
> 9. Синопсы Фильмов
> 10. Гороскоп
> 11. Народные мудрости

* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.balayandex_get('Deviant', 9)
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|text - Сгенерированный текст.
----|key - Текст который вы передали.
~~~



***

## <a name="TranslatorEmj"></a> TranslatorEmj (Переводчик текста в эмоджи):
* Метод: translator_emj(text,lang)
* Описание: Переводит текст с английского или русского в эмоджи.
* Параметр 1: text - Слово или предложение, которое необходимо перевести.
* Параметр 2: lang - Язык с которого нужно перевести, поддерживает только _ru_ и _en_
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.translator_emj('Привет','ru')
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|text - переведённый текст.
~~~

***

## <a name="KeyGenerator"></a> KeyGenerator (Генератор ключей):
* Метод: generator()
* Описание: Генерирует случайный ключ.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.generator()
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|code- генерируемый текст
~~~


***

## <a name="GetChatsLink"></a> GetChatsLink (Получает ссылку на чат и информацию по нем.):
* Метод: get_chat_link()
* Автор: https://vk.com/slikkness
* Описание: Получает информацию о случайной беседе и ссылку на вход в нее.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.get_chat_link()
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|name - Название чата.
----|user - Количество участников чата.
----|creator - ID создателя чата.
----|online_admin - Онлайн админ или нет.
----|online_user - Количество частников в онлайне.
----|bots - Массив с ботами в чате.
------|name - Название бота.
------|id - ID бота.
----|link - Ссылка на чат.
~~~

***

## <a name="GetTesterInfo"></a> GetTesterInfo (Проверяет, является ли пользователь тестером и экспертом вк.):
* Метод: get_tester()
* Параметр 1: id - user_id пользователя вк.
* Описание: Получает информации о карточке тестировщика и эксперта пользователя.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.get_tester()
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|tester - массив с информацией о тестере
------|status - Статус пользователя в программе.
------|ball - Количество баллов.
------|reports  - Количество Репортов.
------|top  - Место в рейтинге.
----|expert - массив с информацией о эксперте
------|expert - Является ли пользователь Экспертом
------|topic - тема эксперта. 
------|position - позиция в рейтинге. 
------|actions - количество действий. 
~~~

***

## <a name="Ping"></a> Ping (Получает информацию о пинге):
* Метод: get_ping()
* Описание: Получает информации о пинге.
* Пример: 
~~~python
from deviant import Deviant

dev = Deviant(doken = 'Ваш DOKEN')

deviant_info = dev.get_ping()
print(deviant_info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|ping_vk - Время ответа сервера Вк.
----|ping_deviant - Время ответа сервера Deviant.
~~~


***

## <a name="GetWhatAnime"></a> GetWhatAnime (Ищет аниме по скриншоту):
* Метод: get_what_anime(img)
* Описание: Ищет аниме по скриншоту из аниме.
* Параметр: img - ссылка изображения с окончанием на ".png" и ".jpg".
* Пример: 
~~~python
#На данный момент, данного метода нет в модуле. (Поэтому используем Requests)
import requests

img = "https://pm1.narvii.com/6505/fa89d828ec6e623031aea6a4f0ca34720bcd8fa2_hq.jpg" #Тут вставьте свою ссылку на скриншот.
info = requests.post("https://deviantapi.pythonanywhere.com/api/GetWhatAnime?img={}".format(img)).json()

print(info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|title - Массив с названиями аниме.
------|orig_name - Оригинальное название.
------|romaji_name - Романдзи название.
------|english_name - Название на английськом.
----|synonyms - Список синонимных названий.
----|accuracy - Точность поиска.
----|hentai - Присутсвует ли хентай.
----|episode - Эпизод в аниме.
----|rating - Рейтинг.
~~~


***

## <a name="GetGroupsSubscription"></a> GetGroupsSubscription (Проверяет общие подписки на открытие группы пользователей) :
* Метод: get_groups_sub(id,user_id)
* Описание: Проверяет общие подписки пользователе1
* Параметр 1: id - id пользователя кого ищем в подписках групп user_id. 
* Параметр 2: user_id - id пользователя чьи группы проверяем. 
* Пример: 
~~~python
#На данный момент, данного метода нет в модуле. (Поэтому используем Requests)
import requests

doken = "ВАШ_ТОКЕН_ИЛИ_DOKEN" 

id = 1
user_id = 2
requests.post("https://deviantapi.pythonanywhere.com/api/GetGroupsSubscription?id={}&user_id={}&doken={}".format(id, user_id,doken)).json()

print(info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|verified - Сколько групп проверено.
----|count - Количество общих групп. (В след, обновление) 
----|groups - массив групп, в которых есть общие подписки. 
------|key - ключ id группы, массив. 
--------|name - название группы. 
--------|screen_name - короткая ссылка группы. 

~~~


***

## <a name="GetStickersGift"></a> GetStickersGift(Получает подаренные стикеры) :
* Метод: get_gift_stickers(id,count)
* Описание: Получает пользователей, которые подарили пользователю стикеры.
* Параметр 1: id - id пользователя вк, подарки которого проверяем. 
* Параметр 2: count - Количество подарков, которое проверяем. (По дефолту 100)
* Пример: 
~~~python
#На данный момент, данного метода нет в модуле. (Поэтому используем Requests)
import requests

doken = "ВАШ_ТОКЕН_ИЛИ_DOKEN" 

id = 214615503
count = 50
requests.post("https://deviantapi.pythonanywhere.com/api/GetStickersGift?id={}&count={}&doken={}".format(id,count,doken)).json()

print(info)
~~~

* Результат:
~~~python
--|deviant - Массив с результатом.
----|count - Массив с количеством подаренных стикеров.
------|gift -  Количество подаренных стикеров.
------|pack - Обычных наборов.
------|style - Наборы стили.
------|animation - Анимированные наборы.
------|random_all - Общее количество наборов на выбор.
------|random_animation - Количество анимированных наборов на выбор.
------|random_pack - Количество обычных наборов на выбор.
----|price- Массив с ценнами.
------|gift - Массив с общими ценами, всех подаренных стикеров.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|pack - Массив с ценами, всех подаренных обычных наборов.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|style - Массив с ценами, всех подаренных стилей.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|animation - Массив с ценами, всех подаренных анимированных наборов.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|random - Массив с ценами, всех подаренных наборов на выбор.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|random_animation - Массив с ценами, всех подаренных анимированных наборов на выбор.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
------|random_pack - Массив с ценами, всех подаренных наборов на выбор.
--------|vote - Цена в голосах.
--------|rub - Цена в рублях.
----|user - Массив с пользователями которые дарили подарки.
------|key - user_id пользователя вк.
--------|count - Массив с количеством подаренных наборов от пользователя. 
----------|gift - Общее количество. 
----------|pack - Количество обычных наборов
----------|style - Количество стилей. 
----------|anim - Количество анимированных. 
----------|random - Общее количество наборов на выбор. 
----------|random_anim - Количество анимированных на выбор наборов. 
----------|random_pack - Количество обычных наборов на выбор. 
--------|price - Массив с ценами.
----------|gift_vote - Общая цена в голосах. 
----------|gift_rub - Общая цена в рублях. 
----------|pack_vote - Цена обычных наборов в голосах. 
----------|pack_rub - Цена обычных наборов в рублях. 
----------|style_vote - Цена стилей в голосах. 
----------|style_rub - Цена стилей в рублях. 
----------|anim_vote - Цена анимированных наборов в голосах. 
----------|anim_rub - Цена анимированных наборов в рублях. 
----------|random_all - Общая цена наборов на выбор в голосах. 
----------|random_anim - Цена анимированных наборов на выбор в голосах. 
----------|random_pack - Цена обычных наборов на выбор в голосах. 
~~~