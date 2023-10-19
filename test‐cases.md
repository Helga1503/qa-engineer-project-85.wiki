---
- summary: |
    Успешная регистрация на сайте
  requirement: |
    При вводе всех данных пользователь должен быть зарегистрирован на сайте
  prerequisites: |
    Наличие существующего email-адреса 
  test-data: |
    Nickname = Helga 
    Email = mokinao@inbox.ru
    Password = poiu7777777
  steps:
    - Вводим Nickname
    - Вводим email
    - Вводим пароль
    - Подтверждаем пароль
    - Нажимаем кнопку «Submit»
  expected-result: |
    Пользователь должен попасть на главную страницу

- summary: |
    Успешная авторизация на сайте с помощью Git
  requirement: |
    При наличии профиля на Github пользователь должен быть авторизован
  prerequisites: |
    открыта страница https://codebattle.hexlet.io/session/new?locale=en&next=%2Fremind_password и у пользователя есть профиль на Github
  test-data: |
    -
  steps:
    - Нажимаем на кнопку "Sign in with Github"
    - Вводим email
    - Вводим пароль
    - Подтверждаем пароль
    - Нажимаем кнопку «Submit»
  expected-result: |
    Пользователь должен попасть на главную страницу

- summary: |
    Успешная авторизация на сайте
  requirement: |
    При корректном вводе данных пользователь должен быть авторизован на сайте
  prerequisites: |
    открыта страница https://codebattle.hexlet.io/session/new?locale=en&next=%2Fremind_password
  test-data: | 
    Email = mokinao@inbox.ru
    Password = poiu7777777
  steps:
    - Вводим email
    - Вводим пароль
    - Нажимаем кнопку «Submit»
  expected-result: |
    Пользователь должен попасть на главную страницу

- summary: |
    Успешное восстановление пароля
  requirement: |
    Пользователь должен иметь возможность восстановить пароль
  prerequisites:
    окно входа на сайт https://codebattle.hexlet.io/session/new?locale=en&next=%2F
  test-data: |
    - 
  steps:
    - Нажимаем на ссылку "Forgot your password?"
    - В появившемся окне вводим email
    - Нажимаем "Submit"
  expected-result: |
    На почту должна прийти ссылка для сброса пароля

- summary: |
    Успешное отправление личного сообщения пользователям в сети
  requirement: |
    Пользователь может отправлять другим пользователям личное сообщение
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F и наличие пользователей в сети
  test-data: |
    - 
  steps:
    - Находим внизу посередине сайта элемент страницы с названием "Online players"
    - кликаем левой кнопкой мыши по пользователю, кому хотим отправить сообщение
    - в появившемся окне выбираем "Direct message"
    - в проявившемся окне набираем: "Hello"
    - нажимаем "Send"
  expected-result: |
    Сообщение должно отправится в чат

- summary: |
    Успешное отправление личного сообщения в общий чат
  requirement: |
    Пользователь может отправлять сообщения в общий чат
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим слева внизу посередине сайта окно для сообщений
    - кликаем левой кнопкой мыши по пользователю, кому хотим отправить сообщение
    - кликаем по кнопке выбора получателя сообщения
    - в выпадающем списке выбираем "General"
    - набираем текс "Hello"
    - нажимаем "Send"
  expected-result: |
    Сообщение должно отправится в общий чат

- summary: |
    Успешное создание новой игры с ботом
  requirement: |
    Пользователь должен иметь возможность создавать новую игру с ботом
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Game Type" выбираем "With a bot"
    - кликаем по кнопке "Create battle"
  expected-result: |
    Появляется страница с игрой

- summary: |
    Успешное создание новой игры с пользователями в сети
  requirement: |
    Пользователь должен иметь возможность создавать новую игру с пользователями в сети
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Game Type" выбираем "With others users"
    - кликаем по кнопке "Create battle"
  expected-result: |
    На главной странице во вкладе "LOBBY" появляется игра со статусом "Continue"

- summary: |
    Успешная отправка пользователю приглашения к игре
  requirement: |
    Пользователь должен иметь возможность отправлять приглашение к игре другим пользователям
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Game Type" выбираем "With a friend"
    - в пункте "Choose opponent" выбираем друга
    - кликаем по кнопке "Create battle"
  expected-result: |
    На главной странице при нажатии на иконку мечей появится сообщение: "You invited name_friend"

- summary: |
    Успешное задание уровня игры
  requirement: |
    Пользователь должен иметь возможность задавать уровень игры
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Level" выбираем нужный уровень "4 звезды"
    - кликаем по кнопке "Create battle"
  expected-result: |
    Запускается игра четвёртого уровня сложности

- summary: |
    Успешное задание тайминга игры
  requirement: |
    Пользователь должен иметь возможность задавать тайминг игры
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Time control"  устанавливаем ползунком 28 минут
    - кликаем по кнопке "Create battle"
  expected-result: |
    Запускается игра с установленным ограничением в 28 минут

- summary: |
    Успешное задание игры по тегам
  requirement: |
    Пользователь должен иметь возможность задавать игру по тегам
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F 
  test-data: |
    - 
  steps:
    - Находим справа кнопку "CREATE A GAME"
    - Кликаем по ней
    - в всплывающем окне в пункте "Choose task by name or tags"  устанавливаем  тег "string"
    - кликаем по кнопке "Create battle"
  expected-result: |
    Запускается игра на тему работы со строками

- summary: |
    Успешное принятие приглашения на игру
  requirement: |
    Пользователь должен иметь возможность принимать приглашение на игру
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F и пользователю отправлено приглашение
  test-data: |
    - 
  steps:
    - Находим в правом верхнем углу иконку мечей
    - Кликаем по ней
    - В появившемся окне выбираем: "Accept"
  expected-result: |
     Запускается игра

- summary: |
    Успешное отклонение приглашения на игру
  requirement: |
    Пользователь должен иметь возможность отклонять приглашение на игру
  prerequisites:
    главная страница сайта https://codebattle.hexlet.io/session/new?locale=en&next=%2F и пользователю отправлено приглашение
  test-data: |
    - 
  steps:
    - Находим в правом верхнем углу иконку мечей
    - Кликаем по ней
    - В появившемся окне выбираем: "Decline"
  expected-result: |
     Остается главная страница

- summary: |
    Успешный выбор языка программирования в игре
  requirement: |
    Пользователь должен иметь возможность выбирать язык в запущенной игре
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ запущенной игры
  test-data: |
    - 
  steps:
    - Находим посередине экрана панель управления
    - выбираем первую кнопку слева
    - Кликаем по ней
    - В появившемся списке выбираем язык "Python"
  expected-result: |
     В редакторе появляются заголовки, соответствующие языку Python

- summary: |
    Успешный набор кода в окне редактирования
  requirement: |
    Пользователь должен иметь возможность набирать код в окне редактирования
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ запущенной игры
  test-data: |
    - 
  steps:
    - Слева внизу находим окно редактирования кода
    - набираем код
  expected-result: |
     Код отображается в окне редактирования

- summary: |
    Успешный сброс кода в окне редактирования
  requirement: |
    Пользователь должен иметь возможность сбрасывать код в окне редактирования
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ запущенной игры и набран код в окне редактирования
  test-data: |
    - 
  steps:
    - На панели управления выпираем кнопку "resert button"
    - кликаем по ней
  expected-result: |
     Код сбрасывается в окне редактирования

- summary: |
    Успешная проверка решения
  requirement: |
    Пользователь должен иметь возможность проверять решения
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ запущенной игры и набран код в окне редактирования
  test-data: |
    - 
  steps:
    - На панели управления выбираем кнопку "Check button"
    - кликаем по ней
  expected-result: |
     Появляется поле "Result output"

- summary: |
    Успешная проверка возможности сдаться во время игры 
  requirement: |
    Пользователь должен иметь возможность сдаться во время игры
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ запущенной игры 
  test-data: |
    - 
  steps:
    - На панели управления выбираем кнопку "Give up"
    - кликаем по ней
  expected-result: |
    Появляется окно с сообщением: ""If you read this you've lost the game"

- summary: |
    Успешное создание матча-реванша
  requirement: |
    Пользователь должен иметь возможность взять матч-реванш
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ и игра проиграна пользователем
  test-data: |
    - 
  steps:
    - справа рядом с окном противника находим кнопку "Rematch"
    - кликаем по ней
  expected-result: |
    Запускается новая игра

- summary: |
    Успешное дорешивание задачи в случае проигрыша
  requirement: |
     В случае проигрыша пользователь должен иметь возможность дорешать задачу
  prerequisites:
    открыта страница https://codebattle.hexlet.io/games/ и игра проиграна пользователем
  test-data: |
    - 
  steps:
    - дописываем код задачи
    - На панели управления выбираем кнопку "Check button"
    - Кликаем по ней
  expected-result: |
    Появляется поле "Result output"