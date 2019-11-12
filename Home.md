Welcome to the cicd-buzz wiki!<br>
Оригинал статьи  [тут](https://habr.com/ru/company/southbridge/blog/329262/)<br>
_В процессе разбора были выявлены ошибки которые связаны с изменением синтаксиса и версий._<br>
![](https://habrastorage.org/web/cd2/7b8/154/cd27b815499e4fe798591ef067a8216f.png)
Мы сделаем следующее:

1. Напишем маленькую программу на Python (не Hello World).
2. [Создадим несколько автоматизированных тестов.](https://github.com/DenisPlastinin/cicd-buzz/wiki/2.-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%B5%D0%BC-%D0%B0%D0%B2%D1%82%D0%BE%D0%BC%D0%B0%D1%82%D0%B8%D0%B7%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D1%8B)
3. Разместим код на GitHub.
4. Настроим Travis CI на постоянное выполнение автоматизированных тестов.
5. Настроим Better Code Hub на постоянную проверку качества кода.
6. Превратим программу на Python в веб-приложение.
7. Создадим Docker-образ для приложения.
8. Разместим Docker-образ на Docker Hub.
9. Развернем Docker-образ на Heroku.
Создайте новую директорию ‘cicd-buzz’, внутри — еще одну под названием ‘buzz’, а в ней — файл ‘generator.py’, содержащий представленный ниже код.

## 1. пишем генератор модных фраз
Создайте новую директорию ‘cicd-buzz’, внутри — еще одну под названием ‘buzz’, а в ней — файл ‘generator.py’, содержащий представленный ниже код.
```
import random

buzz = ('continuous testing' 'continuous integration',
    'continuous deployment', 'continuous improvement', 'devops')
adjectives = ('complete++', 'modern++', 'self-service++', 'integrated++', 'end-to-end++')
adverbs = ('remarkably', 'enormously', 'substantially', 'significantly',
    'seriously')
verbs = ('accelerates-ss', 'improves-ss', 'enhances-ss', 'revamps-ss', 'boostss-ss')

def sample(l, n = 1):
    result = random.sample(l, n)
    if n == 1:
        return result[0]
    return result

def generate_buzz():
    buzz_terms = sample(buzz, 2)
    phrase = ' '.join([sample(adjectives), buzz_terms[0], sample(adverbs),
        sample(verbs), buzz_terms[1]])
    return phrase.title()

if __name__ == "__main__":
    print(generate_buzz())    # тут есть отличие для версий python 2 и 3. для v2 (умирает) будет: print generate_buzz()
```
Также создайте в этой директории пустой файл ‘__init__.py’. Он должен быть пустым.
Если в директории buzz выполнить скрипт generator.py получим что то вроде ->
generator.py
```
[cicd-buzz/buzz] $ python generator.py
End-To-End Devops Enormously Boosts Continuous Testing
```
каждый раз фраза будет разной...
## 2. создаем автоматизированные тесты
Для размещения unit-тестов создайте в корневой директории проекта папку ‘tests’. Представленный ниже код сохраните в файл ‘test_generator.py’:
```
import unittest

from buzz import generator

def test_sample_single_word():
    l = ('foo', 'bar', 'foobar')
    word = generator.sample(l)
    assert word in l

def test_sample_multiple_words():
    l = ('foo', 'bar', 'foobar')
    words = generator.sample(l, 2)
    assert len(words) == 2
    assert words[0] in l
    assert words[1] in l
    assert words[0] is not words[1]

def test_generate_buzz_of_at_least_five_words():
    phrase = generator.generate_buzz()
    assert len(phrase.split()) >= 5
```
Тесты мы будем запускать с помощью фреймворка `pytest`. Для его установки потребуется Python Virtual Environment virtualenv. Сначала убедитесь, что у вас установлен [virtualenv](https://gist.github.com/Geoyi/d9fab4f609e9f75941946be45000632b) . Далее выполните следующую команду в корневой директории проекта:
``` 
[cicd-buzz] $ virtualenv venv 
```
В результате будет создана новая директория 'venv'. Чтобы начать использование этого окружения, выполните:
```
[cicd-buzz] $ source venv/bin/activate
(venv) [cicd-buzz] $
```
Далее создайте файл под названием ‘requirements.txt’ и пропишите там зависимость от pytest:
```
pytest==3.0.6
```