Welcome to the cicd-buzz wiki!<br>
Оригинал статьи  [тут](https://habr.com/ru/company/southbridge/blog/329262/)<br>
_В процессе разбора были выявлены неточности которые связаны с изменением синтаксиса и версий._<br>
![](https://habrastorage.org/web/cd2/7b8/154/cd27b815499e4fe798591ef067a8216f.png)
Мы сделаем следующее:

1. [Напишем маленькую программу на Python (не Hello World).](https://github.com/DenisPlastinin/cicd-buzz/wiki/1.-%D0%9F%D0%B8%D1%88%D0%B5%D0%BC-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80-%D0%BC%D0%BE%D0%B4%D0%BD%D1%8B%D1%85-%D1%84%D1%80%D0%B0%D0%B7)
2. [Создадим несколько автоматизированных тестов.](https://github.com/DenisPlastinin/cicd-buzz/wiki/2.-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%B5%D0%BC-%D0%B0%D0%B2%D1%82%D0%BE%D0%BC%D0%B0%D1%82%D0%B8%D0%B7%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D1%8B)
3. [Разместим код на GitHub.](https://github.com/DenisPlastinin/cicd-buzz/wiki/3.-%D0%A0%D0%B0%D0%B7%D0%BC%D0%B5%D1%81%D1%82%D0%B8%D0%BC-%D0%BA%D0%BE%D0%B4-%D0%BD%D0%B0-GitHub)
4. [Настроим Travis CI на постоянное выполнение автоматизированных тестов.](https://github.com/DenisPlastinin/cicd-buzz/wiki/4.-%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D0%BC-Travis-CI-%D0%BD%D0%B0-%D0%BF%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%BD%D0%BE%D0%B5-%D0%B2%D1%8B%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B0%D0%B2%D1%82%D0%BE%D0%BC%D0%B0%D1%82%D0%B8%D0%B7%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D1%82%D0%B5%D1%81%D1%82%D0%BE%D0%B2)
5. [Настроим Better Code Hub на постоянную проверку качества кода. ](https://github.com/DenisPlastinin/cicd-buzz/wiki/5.-%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D1%8F%D0%B5%D0%BC-%D0%B2-%D1%86%D0%B5%D0%BF%D0%BE%D1%87%D0%BA%D1%83-Better-Code-Hub)
6. [Превратим программу на Python в веб-приложение.](https://github.com/DenisPlastinin/cicd-buzz/wiki/6.-%D0%9F%D1%80%D0%B5%D0%B2%D1%80%D0%B0%D1%89%D0%B0%D0%B5%D0%BC-buzz-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80-%D0%B2-%D0%BF%D1%80%D0%BE%D1%81%D1%82%D0%BE%D0%B5-%D0%B2%D0%B5%D0%B1-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)
7. [Создадим Docker-образ для приложения.](https://github.com/DenisPlastinin/cicd-buzz/wiki/7.-%D0%9A%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80%D0%B8%D0%B7%D0%B8%D1%80%D1%83%D0%B5%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D1%8C%D1%8E-docker)
8. [Разместим Docker-образ на Docker Hub.](https://github.com/DenisPlastinin/cicd-buzz/wiki/8.-%D0%9F%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%BD%D0%B0-Docker-Hub)
9. [Развернем Docker-образ на Heroku.](https://github.com/DenisPlastinin/cicd-buzz/wiki/9.--%D0%A0%D0%B0%D0%B7%D0%B2%D0%B5%D1%80%D1%82%D1%8B%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BD%D0%B0-Heroku)
10. [CI/CD для победы](https://github.com/DenisPlastinin/cicd-buzz/wiki/10.-CI-CD-%D0%B4%D0%BB%D1%8F-%D0%BF%D0%BE%D0%B1%D0%B5%D0%B4%D1%8B)
11. [В другие облака...](https://github.com/DenisPlastinin/cicd-buzz/wiki/11.-%D0%92-%D0%B4%D1%80%D1%83%D0%B3%D0%B8%D0%B5-%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D0%B0)
