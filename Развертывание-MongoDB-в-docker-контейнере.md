Было принято решение развернуть БД в контейнере для удобства локальной разработки.
Для того, чтобы ее поднять, необходимо:\
```docker daemon``` в Linux или ```Docker Desktop``` в Windows
### Запуск контейнера:
Для запуска контейнера необходимо, находясь в директории ```/server```, ввести команду 
```
docker compose up
```
![image](https://github.com/moevm/mse1h2024-moodle/assets/90745021/da5c44af-d19d-4faf-b8fa-9c406b8380b8)

### Подключение к базе данных:
Для примера подключения и ручного добавления данных воспользуемся MongoDB Compass \
Реквизиты для подключения указаны в файле `.env`, используемый порт: 27017 \
Укажем эти данные в приложении: \
![image](https://github.com/moevm/mse1h2024-moodle/assets/90745021/24e6e944-7b79-42c8-931f-695c105eb55e) \
Для примера в базу данных были добавлены следующие данные: \
Коллекция **users**
![image](https://github.com/moevm/mse1h2024-moodle/assets/90745021/e65f093a-9dc6-442e-b3c1-841808b2e6cd) \
Коллекция **statistics** \
![image](https://github.com/moevm/mse1h2024-moodle/assets/90745021/a25eb0eb-2828-430e-b5bc-014043a4ca06)

