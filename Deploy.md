# Деплой приложение из Dockerfile

1. Спуллить репозиторий 

```git pull https://github.com/leramorozova/EDGrPol.git```

2. Перейти в папку репозитория

```cd EDGrPol```

3. Переключиться на ветку develop

```git checkout develop```

4. Установить и настроить docker, если требуется

5. Собрать образ приложения

```docker build . -t edgrpol_image```

6. Создать и запустить контейнер в фоновом режиме

```docker run -d -it --name edgrpol -p <ваш порт>:8000 edgrpol_image```