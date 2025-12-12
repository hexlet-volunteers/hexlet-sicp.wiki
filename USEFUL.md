### Полезные статьи

* [Почему не нужно бояться опенсорса: студенты Хекслета о пользе участия в проектах с открытым исходным кодом](https://ru.hexlet.io/blog/posts/open-sourse-ne-strashen)
* [Как присоединиться к работе над опенсорсом, что такое PS1 и другие вопросы: отвечает разработчик Хекслета Андрей Мошков](https://ru.hexlet.io/blog/posts/kak-prisoedinitsya-k-rabote-nad-opensorsom-chto-takoe-ps1-i-drugie-voprosy-otvechaet-razrabotchik-heksleta-andrey-moshkov) -
* [Codebattle, или Как опенсорс-проект даёт опыт программирования и помогает строить карьеру](https://ru.hexlet.io/blog/posts/codebattle-ili-kak-opensors-proekt-dayot-opyt-programmirovaniya-i-pomogaet-stroit-karieru)
* [Как нужно и не нужно делать - 45 примеров](https://hackernoon.com/45-github-issues-dos-and-donts-dfec9ab4b612) - Как нужно и не нужно делать на GitHub.
* [Процесс работы с опенсорс проектами](https://ru.hexlet.io/blog/posts/Open-Source-github)

## Git/Github

* [Github CLI](https://cli.github.com/) - утилита для работы с репозиториями
* [git-extras](https://github.com/tj/git-extras/blob/master/Commands.md) - полезное расширение с разными командами
* [zsh](https://habr.com/ru/articles/776290/) - инструкция по установке
    * [oh my zsh](https://ohmyz.sh/) - расширение для кастомизации zsh
    * [git plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git) - плагин для гита с алиасами и прочим.


### Работа с Pull request

1. Создавайте отдельную ветку в своем форке. Оставьте main без ваших изменений. Тогда вы сможете создавать еще одну ветку, в которой будут отдельные изменения
2. Не стесняйтесь создавать Pull request в Draft. Так можно увидеть, над чем вы работаете, помочь, если будут вопросы. Посмотрите видео[ Для чего создавать пустой Pull Request](https://www.youtube.com/watch?v=XVj0k5u_UV4)
3. Не берите несколько задач в работу. Бывает, что задач много, они все интересные. Но, лучше доделать одну, чем сделать пять на половину.
4. Будьте активными. Изучите ищщусы в проекте, берите задачи в работу, задавайте вопросы, разбирайте проблему, почему это надо, как надо. Иногда кажется, что все понятно, но это может быть обманчиво. В Github есть Discussions - аналог реддита/форума, где можно вести обсуждения.
* [Youtube - Как создать Pull request в опенсорсе](https://www.youtube.com/watch?v=pUT3mx1ZRUM)
* [Ответ на вопрос - Как актуализировать ветку в Git](https://ru.hexlet.io/qna/git/questions/kak-aktualizirovat-vetku-v-pull-request)


### Полезные команды

```bash
# клонируем наш форк
git clone 
# тянем изменения
git pull origin
# добавляем репо Хекслета как апстрим
git remote add upstream https://github.com/Hexlet/hexlet-sicp 
# синхронизация нашего мейна с мейном Хекслета
git pull --rebase upstream main 
# создание ветки
git switch -c my-feature 
# запушить ветку и связать удаленную ветку со своей
git push --set-upstream origin main 
```
