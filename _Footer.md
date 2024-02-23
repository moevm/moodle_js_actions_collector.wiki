# Пользовательские сценарии
# Постановки задач
# Обзор стека технологий
## JS-библиотеки для модуля отслеживания действий на странице
### Формулировка задачи
Необходимо реализовать модуль, который позволит собирать информацию о действиях пользователя на web-странице, формировать запрос и отправлять эти данные на web-сервер.
### Критерии сравнения библиотек
* Функциональность
* Поддержка
* Покрытие документацией
* Тип лицензии
* Сложность применения

### Библиотека [Interactor](https://github.com/greenstick/interactor)
#### Описание
Простой, легкий (размер < 5 КБ), без внешних зависимостей,  трекер взаимодействия с веб-сайтами для личных веб-сайтов и веб-проектов.
Собирает данные об использовании и отправляет их на сервер, определенный пользователем.
#### Плюсы:
* Позволяет отслеживать все основные события на странице - клики по элементам, нажатия клавиш
* Собирает логи в json и отправляет на указанный сервер.
* Тип лицензии - BSD
* Простая интеграция в HTML
#### Минусы:
* Последний релиз был в 2018 году, возможно, репозиторий больше не поддерживается
* Отсутствие документации
#### Пример интеграции на страницу:
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Interaction Tracker Example</title>
	</head>
	<body>
		<div class="interaction"></div>
		<div class="interaction"></div>
		<div class="interaction"></div>
		<div class="conversion"></div>
		<script src="interactor.min.js" type="application/javascript"></script>
		<script>
			// An example instantiation with custom arguments
			var interactions = new Interactor({
				interactions            : true,
				interactionElement      : "interaction",
				interactionEvents       : ["mousedown", "mouseup", "touchstart", "touchend"],
				conversions             : true,
				conversionElement       : "conversion",
				conversionEvents        : ["mouseup", "touchend"],
				endpoint                : '/usage/interactions',
				async                   : true,
				debug                   : false
			});
		</script>
	</body>
</html>
```
Ссылка на рабочий пример использования: [example of interactor](https://www.benjamincordier.com/interactor/)

### Библиотека [Open Web Analitycs](https://github.com/Open-Web-Analytics)
#### Описание
Open Web Analytics - это альтернатива коммерческим инструментам веб-аналитики с открытым исходным кодом, таким как Google Analytics. Это программное обеспечение позволяет вам контролировать данные, которые вы собираете о пользователях ваших веб-сайтов или приложений.

Этот репозиторий устанавливает сервер OWA и клиент отслеживания Javascript, которые можно легко добавлять на веб-страницы. 
#### Плюсы:
* Данные хранятся на собственном сервере
* Имеет UI для отслеживания статистики
* Богатая документация
* API для доступа к данным с сервера
* Тип лицензии - GPL
#### Минусы:
* Избыточный функционал
* Необходимо разворачивать сервер на PHP
* Возможны трудности с отслеживанием действий в рамках одной сессии
#### Пример интеграции из документации: [JS-tracker](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Javascript-Tracker)

### Библиотека [browser-activity-tracker](https://github.com/fanesz/browser-activity-tracker)
#### Описание
В соответствии со своим названием, это модуль, который содержит функции для отслеживания любых действий, выполняемых пользователем.

Отслеживаемыми действиями являются переключение приложений, смена вкладок браузера, клики мыши, нажатия клавиатуры, а также когда мышь наводится на определенные компоненты.
#### Плюсы:
* Лицензия - MIT
* Функционал схож с Interactor
#### Минусы:
* Примеры на npm только для React
* Малоинформативные логи
* Отсутствие поддержки
* Нет документации
#### Пример интеграции
```js
import { useState } from 'react';
import { pageTracker } from "@fanesz/browser-activity-tracker"

export default function App() {
  const [isStart, setIsStart] = useState(false);
  // You can change isStart with button or something
  // because the result of pageActivities only triggered after
  // isStart changed from true to false
  
  const pageActivities = pageTracker(isStart);
  // pageActivities returns an array of objects
  // where each object contains activity names and timestamps

  return (
    <div>
      <button onClick={() => setIsStart(prev => !prev)}>
        {isStart ? 'stop' : 'start'}
      </button>

      {pageActivities.map((item) => (
        <div>
          {item.activity} - {item.timestamp.toLocaleTimeString()}
        </div>
      ))}

      {/*
        example result when switching aplication and then switching browser tab
        aplOut - 11:02:44 PM
        aplIn - 11:02:44 PM
        pageOut - 11:02:45 PM
        pageIn - 11:02:46 PM
      */}
    </div>
  )
}
```
### Библиотека [activity-tracker](https://github.com/linkorb/activity-tracker)
#### Описание
activity-tracker.js это простой способ отслеживать поведение пользователей на стороне браузера. Это полезно для анализа поведения пользователей при чтении ваших веб-статей.
#### Плюсы:
* Альтернатива Interactor
* Не защищен лицензией
#### Минусы:
* Отсутствие информации в репозитории, в каком формате отсылаются данные на сервер
* Последний релиз 6 лет назад
* Мало документации
#### Пример интеграции
```html
<!-- platform.js is used for reporting the agent info. optional -->
<script src="node_modules/platform/platform.js"></script>
<!-- load activity-tracker -->
<script src="dist/at.min.js"></script>
<!-- configuread activity-tracker -->
<script>
    // turn on debug mode. Optional
    at('debug')

    // serverUri is required
    // without serverUri nothing is recorded, nor reported

    // server address to report to - websocket
    // at('sender', 'websocket'); // optional, the default sender is websocket
    at('serverUri', 'ws://127.0.0.1:7777')

    // server address to report to - ajax
    at('sender', 'xmlhttp')
    at('serverUri', 'http://localhost/myWebserver')
    
    // time interval to report to the server, in ms. Optional, default 5000
    at('reportInterval', 6000) 

    // custom/meta variables. Optional
    at('meta', 'meRock')
    at('meta', 'contentId', 6)
    at('meta', 'userGroup', 'Cool people')
    at('meta', 'requestId', 'aa-bb-cc-dd-eee')
</script>
```
### Промежуточный итог
На данном этапе, в рамках поставленной задачи и заявленных требований, наиболее подходящим вариантом можно назвать [Interactor](https://github.com/greenstick/interactor). Он более остальных соответствует требованиям и прост в интеграции. Несмотря на то, что [Open Web Analitycs](https://github.com/Open-Web-Analytics) имеет более активную поддержку и богатую документацию, его функционал избыточен (но в рамках разработки, возможно, имеет смысл его опробовать).

## Web-фреймворки для серверной части
### Формулировка задачи
Необходимо реализовать серверную часть приложения, которая получает данные из модуля сбора статистики и сохраняет их в NoSQL базу данных (MongoDB).
### Фреймворк [Django](https://www.djangoproject.com/)
#### Описание
Django - это полнофункциональный веб-фреймворк для создания сложных веб-приложений на Python. Он включает в себя множество инструментов и функций, таких как аутентификация пользователей, административный интерфейс, ORM и многое другое.
#### Плюсы:
* Большое сообщество
* Полнофункциональность
* Масштабируемость
#### Минусы:
* Избыточность для небольшого проекта
* Низкая скорость разработки
### Фреймворк [FastAPI](https://fastapi.tiangolo.com/)
#### Описание
FastAPI - это современный, быстрый (как следует из названия) и высокопроизводительный веб-фреймворк для создания API на Python. Он основан на новом стандарте Python для типизации данных (Type Hints), что обеспечивает автоматическую проверку типов данных и генерацию документации. FastAPI использует асинхронные возможности Python, что делает его особенно подходящим для создания масштабируемых и асинхронных веб-приложений. Он предоставляет удобный интерфейс для создания API с помощью аннотаций типов и декораторов.
#### Плюсы:
* Высокая производительность
* Автоматическая генерация документации
* Встроенная валидация данных
* Типизация
#### Минусы:
* Небольшое сообщество
* Мало расширений
* Большой объем кода
### Фреймворк [Flask](https://palletsprojects.com/p/flask/)
#### Описание
Flask - это легкий и гибкий микрофреймворк для создания веб-приложений на Python. Он предоставляет минимальный набор инструментов, который позволяет разработчикам быстро создавать веб-приложения. Flask не навязывает определенную структуру проекта, что делает его очень гибким и позволяет разработчикам выбирать инструменты и библиотеки, которые им больше нравятся. Подходит для прототипирования приложений.
#### Плюсы:
* Легковесный
* Гибкий
* Простой в освоении
#### Минусы:
* Мало инструментов "из коробки"
* Малая масштабируемость
### Промежуточный итог:
_work in progress_