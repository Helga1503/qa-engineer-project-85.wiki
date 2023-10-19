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