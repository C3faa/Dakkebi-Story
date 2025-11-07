README — Gradle wrapper bundle
--------------------------------------
В этот архив включены:
- gradlew              (UNIX shell wrapper script)
- gradlew.bat          (Windows wrapper script)
- gradle/wrapper/gradle-wrapper.properties
- .github/workflows/build.yml

ВАЖНО: файл gradle/wrapper/gradle-wrapper.jar **не включён** в этот архив.
Gradle Wrapper требует этот JAR для запуска `./gradlew`. Без него команда выдаст ошибку.

Почему я не включил JAR:
- gradle-wrapper.jar — это бинарный файл, который обычно генерируется командой `gradle wrapper`
  или поставляется из другого проекта. Я не могу автоматически получить корректную версию JAR
  в этой среде.

Два варианта решения (выбери любой):

1) Сгенерировать gradle-wrapper.jar локально (если у вас установлен gradle):
   В корне вашего проекта выполните:
     gradle wrapper
   Это создаст gradle/wrapper/gradle-wrapper.jar и обновит файлы wrapper (если нужно).
   Затем закоммитьте gradle/wrapper/gradle-wrapper.jar и закройте изменения в репозиторий.

2) Скопировать gradle-wrapper.jar из другого работающего проекта:
   - Найдите в другом проекте gradle/wrapper/gradle-wrapper.jar и скопируйте его в ваш проект.
   - Закоммитьте его в репозиторий.

После того как gradle-wrapper.jar будет в репозитории, GitHub Actions (workflow) будет работать:
  - workflow: .github/workflows/build.yml
  - Он должен запускать:
      chmod +x gradlew
      ./gradlew build

Примечание: Вы также можете использовать Gradle без wrapper на CI, установив Gradle в образе runners,
но wrapper — более надёжный путь.

Если хочешь, я могу:
- Попытаться создать валидный gradle-wrapper.jar (но для этого мне нужно доступ к интернету и
  конкретной версии Gradle — ты можешь подтвердить, какую версию хочешь).
- Либо я создам архив с placeholder gradle-wrapper.jar (НЕ рабочий) — но это даст ложное ощущение,
  что всё готово; лучше иметь настоящий JAR.
