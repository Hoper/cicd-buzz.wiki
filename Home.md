Welcome to the cicd-buzz wiki!<br>
Оригинал статьи  [тут](https://habr.com/ru/company/southbridge/blog/329262/)<br>
_В процессе разбора были выявлены ошибки которые связаны с изменением синтаксиса и версий._<br>
![](https://habrastorage.org/web/cd2/7b8/154/cd27b815499e4fe798591ef067a8216f.png)
Мы сделаем следующее:

1. Напишем маленькую программу на Python (не Hello World).
2. Создадим несколько автоматизированных тестов.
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
