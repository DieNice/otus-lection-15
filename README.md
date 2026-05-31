# Инфраструктурные паттерны



## Постановка задачи 

**Цель**:

В этом ДЗ вы создадите простейший RESTful CRUD.

Описание/Пошаговая инструкция выполнения домашнего задания:

**Вариант 1 (С КОДОМ)**  
  
Сделать простейший RESTful CRUD по созданию, удалению, просмотру и обновлению пользователей.  
  
Пример API
```yml
openapi: 3.0.0
info:
  description: |
    This is simple client API
  version: "1.0.0"
  title: User Service
  contact:
    email: schetinnikov@gmail.com
servers:
  - description: Example Server
    url: http://example.domain/api/v1/
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/otus55/users/1.0.0
tags:
  - name: user
    description: Operations about user
paths:
  /user:
    post:
      tags:
        - user
      summary: Create user
      description: This can only be done by the logged in user.
      operationId: createUser
      responses:
        default:
          description: successful operation
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/User'
            examples:
              sample-user:
                summary: Example
                value:
                  username: johndoe589
                  firstName: John
                  lastName: Doe
                  email: bestjohn@doe.com
                  phone: '+71002003040'
        description: Created user object
        required: true
  /user/{userId}:
    parameters:
    - name: userId
      in: path
      description: ID of user
      required: true
      schema:
        type: integer
        format: int64
    get:
      tags:
        - user
      description: Returns a user based on a single ID, if the user does not have access to the user
      operationId: find user by id
      responses:
        '200':
          description: user response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    delete:
      tags:
        - user
      description: deletes a single user based on the ID supplied
      operationId: deleteUser
      responses:
        '204':
          description: user deleted
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    put:
      tags:
        - user
      description: Update user with User ID supplied
      operationId: updateUser
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/User'
            examples:
              sample-user:
                summary: Example
                value:
                  firstName: Julie
                  lastName: Doe
                  email: bestjohn@doe.com
                  phone: '+71004242424'

      responses:
        '200':
          description: user updated
        default:
          description: unexpected error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  
components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          format: int64
        username:
          type: string
          maxLength: 256
        firstName:
          type: string
        lastName:
          type: string
        email:
          type: string
          format: email
        phone:
          type: string
          format: phone
    Error:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: integer
          format: int32
        message:
          type: string

  requestBodies:
    UserArray:
      content:
        application/json:
          schema:
            type: array
            items:
              $ref: '#/components/schemas/User'
      description: List of user object
      required: true
```

- [пример 1](https://app.swaggerhub.com/apis/otus55/users/1.0.0 "пример 1") ([альтернативная ссылка](https://github.com/MSA-SA-OTUS/hw_materials/blob/main/API/api-example.md "альтернативная ссылка"))
- [пример 2](https://axiomjdk.ru/announcements/2024/12/04/documenting-rest-api-with-swagger/#1-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%B9%D1%82%D0%B5-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82-rest-api "пример 2")

  
Добавить базу данных для приложения. 
Конфигурация приложения должна хранится в Configmaps.
Доступы к БД должны храниться в Secrets.  

Первоначальные миграции должны быть оформлены в качестве Job-ы, если это требуется.  
  
Ingress-ы должны также вести на url arch.homework/ (как и в прошлом задании)
  
На выходе должны быть предоставлена

1. ссылка на директорию в github, где находится директория с манифестами кубернетеса (в виде [pull request](https://docs.github.com/ru/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#creating-the-pull-request "pull request"))
2. инструкция по запуску приложения.
    - команда установки БД из helm, вместе с файлом values.yaml.
    - команда применения первоначальных миграций
    - команда kubectl apply -f, которая запускает в правильном порядке манифесты кубернетеса
3. Postman коллекция, в которой будут представлены примеры запросов к сервису на создание, получение, изменение и удаление пользователя. Важно: в postman коллекции использовать базовый url - arch.homework.
4. Проверить корректность работы приложения используя созданную коллекцию newman run коллекция_постман и приложить скриншот/вывод исполнения корректной работы

  
_Задание со звездочкой:_  
  
Добавить шаблонизацию приложения в helm чартах

  
**Вариант 2 (БЕЗ КОДА)**  
  
В данном ДЗ нужно будет более детально показать как произошло распределение моделей данных(сущностей) между микросервисами.  
  
Подготовить:  
  
ER-диаграмму структуры базы данных (БД) для микросервисов, на которой будут отражены связи между сущностями, ограничения (констрейнты), ключи(foreign keys, primary keys).  
  
Желательно подготовить ddl скрипты проектируемой структуры БД для одного или нескольких ключевых микросервисов.

  

Критерии оценки:

"Принято" - один из вариантов задания выполнен полностью (оба варианта выполнять не требуется)  
"Возвращено на доработку" - задание не выполнено полностью

  

Компетенции:

- Инфраструктура
    - - уметь создать и запустить сервис в Kubernetes, который предоставляет RESTful API и реализует CRUD операции



## Чек-лист

- [x] Подготовка приложения (RESTful CRUD)
- [x] Установить БД в кластер Kubernetes с помощью стабильного Helm-чарта
- [x] Секреты и ConfigMap
- [x] Job для миграций
- [x] Deployment и Service приложения
- [x] Ingress
- [x] Порядок применения манифестов
- [x] Postman коллекция и тестирование
- [x] Задание со звездочкой (Helm-чарт для приложения)


## Порядок применения манифестов


Порядок скорректирован через helm хуки

```shell
helm install postgres-database oci://registry-1.docker.io/bitnamicharts/postgresql -f ./.helm/values/postgres-values.yaml

helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx/ && helm repo update && helm install nginx ingress-nginx/ingress-nginx -f .helm/values/nginx-ingress.yaml

helm install lection-15-release ./.helm -f ./.helm/values.yaml

minikube tunnel

echo "127.0.0.1 arch.homework" >> /etc/hosts

Добавить в C:\Windows\System32\drivers\etc\hosts  127.0.0.1 arch.homework


curl -L http://arch.homework/api/v1/health/
```

## Тестирование

```shell
newman run test/lection-15.postman_collection.json
```

![](docs/result.png)