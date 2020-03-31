# Links
### [Reddit API Documentation](https://www.reddit.com/dev/api/)
### [Reddit API Python Wrapper](https://github.com/praw-dev/praw)
### [Reddit API Python Wrapper Documentation](https://praw.readthedocs.io/en/latest/)
# API Info
## Вимоги
Reddit API використовує [OAuth2](https://github.com/reddit-archive/reddit/wiki/OAuth2) для авторизації клієнтів. Кожен клієнт обмежений до 60-ти запитів на хвилину. Основною вимогою до кожної програми є використання унікального User Agent для свого продукту, з метою легшої індентифікації програми. У разі виявлення копіювання user_agent з інших програм або браузерів, програма буде видалена.
## Технічні можливості API
Основні можливості API які будуть використовуватися в цій програмі - це можливість шукати, зчитувати і створювати коментарі.

.reply(body) - метод який дозволяє відповідати викликаному об'єкту (пост або інший коментар) власним коментарем з вмістом відповідним змінній body.
reddit.subreddit(sub) - метод який знаходить subreddit за його ім'ям (змінна sub)