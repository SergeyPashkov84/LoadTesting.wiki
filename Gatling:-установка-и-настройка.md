1.https://adoptopenjdk.net/ (или https://jdk.java.net/archive/) - версия 17, более новые могут работать некорректно 
<img width="602" height="279" alt="image" src="https://github.com/user-attachments/assets/4ca11d68-e489-4696-946f-32f7f032aa49" />
<img width="602" height="270" alt="image" src="https://github.com/user-attachments/assets/f7f18f35-72c6-4d11-9d01-459362eba908" />

2.https://www.scala-sbt.org/download.html - можно самую новую - просто выбираем свою 
<img width="602" height="424" alt="image" src="https://github.com/user-attachments/assets/b3874b3e-d9be-4b7c-b3d2-44fddace56ef" />

3.Выбираем IDE, если еще нет - https://www.jetbrains.com/idea/ - любая версия или vscode https://code.visualstudio.com/download

4.Выбираем плагины:
https://plugins.jetbrains.com/plugin/1347-scala - упростит вам жизнь при работе со scala idea 
https://marketplace.visualstudio.com/items?itemName=scalameta.metals - упростит вам жизнь при работе со scala vscode

5.Скачиваем проект:
https://github.com/Tinkoff/gatling-samples/tree/main/gatling-http/src/test/scala/ru/tinkoff/load/myhttpservice

6.В File->Settings проставляем нужное JDK и sbt.jar

7.Запускаем, а потом выполняем команду Gatling/testOnly ru.tinkoff.load.myhttpservice.Debug (по-умолчанию это работает с включённым fiddler'ом для упрощения отладки)