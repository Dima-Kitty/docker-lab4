# Лабораторная работа № 4. GitLab CI/CD и Nexus

## Задание 1. Подготовка окружения

С помощью Docker Compose развёрнуты GitLab Community Edition и Nexus Repository Manager. Позднее в конфигурацию добавлен GitLab Runner. Сервисы объединены общей сетью `lab4-net`.

### Конфигурация Docker Compose

Файл `docker-compose.yaml` (итоговая версия):

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    hostname: gitlab.local
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.local:8081'
        puma['worker_processes'] = 0
        sidekiq['concurrency'] = 10
        prometheus_monitoring['enable'] = false
    ports:
      - "127.0.0.1:8081:8081"
    volumes:
      - /srv/lab4/gitlab/config:/etc/gitlab
      - /srv/lab4/gitlab/logs:/var/log/gitlab
      - /srv/lab4/gitlab/data:/var/opt/gitlab
    shm_size: "256m"
    networks:
      lab4:
        aliases:
          - gitlab.local

  nexus:
    image: sonatype/nexus3:latest
    container_name: nexus
    ports:
      - "127.0.0.1:8082:8081"
      - "127.0.0.1:5000:5000"
    volumes:
      - /srv/lab4/nexus/data:/nexus-data
    networks:
      lab4:
        aliases:
          - nexus.local

  runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: unless-stopped
    volumes:
      - /srv/lab4/runner/config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - lab4

networks:
  lab4:
    name: lab4-net
    driver: bridge
```

Имена `gitlab.local` и `nexus.local` сопоставлены с `127.0.0.1` в файле hosts Debian. В Docker-сети доступ к сервисам обеспечивается сетевыми псевдонимами.

| Сервис | Адрес | Назначение |
|---|---|---|
| GitLab | http://gitlab.local:8081 | Хранение исходного кода и управление CI/CD |
| Nexus | http://nexus.local:8082 | Веб-интерфейс менеджера репозиториев |
| Docker-репозиторий Nexus | nexus.local:5000 | Приём и выдача Docker-образов |

### Результат запуска

![Запущенные контейнеры GitLab и Nexus](screenshots/task1_containers.png)

### Интерфейс GitLab

![Работающий GitLab](screenshots/task1_gitlab.png)

### Интерфейс Nexus

![Работающий Nexus](screenshots/task1_nexus.png)


## Задание 2. Создание Python-приложения

В GitLab создан проект `docker-lab4/python-lab`. В репозиторий добавлены файлы приложения, модульных тестов и зависимостей.

### text_tool.py

```python
def count_words(text):
    """Подсчитывает количество слов в тексте."""
    return len(text.split())


def longest_word(text):
    """Находит самое длинное слово в тексте."""
    words = text.split()
    return max(words, key=len) if words else None
```

### test_text_tool.py

```python
import pytest
from text_tool import count_words, longest_word


def test_count_words():
    assert count_words("Hello world") == 2
    assert count_words("") == 0


def test_longest_word():
    assert longest_word("Hello world") == "Hello"
    assert longest_word("") is None
```

### requirements.txt

```text
pytest
```

### Структура репозитория

![Три файла Python-проекта в GitLab](screenshots/task2_repository.png)


## Задание 3. GitLab CI: тестирование, сборка и публикация Docker-образа

### 3.1. Настройка GitLab Runner и тестирование

В Docker Compose добавлен сервис `runner`. В настройках проекта GitLab создан исполнитель `lab4-runner` с разрешением выполнять задания без тегов. Для регистрации использован выданный GitLab токен аутентификации.

![Зарегистрированный GitLab Runner со статусом Online](screenshots/task3_runner.png)

Для запуска собственного пайплайна отключён Auto DevOps. В корне проекта создан файл `.gitlab-ci.yml`. На первом этапе в нём было задание test с образом python:3.10, установкой зависимостей и выполнением команды `pytest --junitxml=report.xml`.

Файл report.xml сохраняется в GitLab в качестве артефакта задания.

![Успешный пайплайн тестирования](screenshots/task3_test_pipeline.png)

![Журнал выполнения pytest](screenshots/task3_test_log.png)

Результат: обнаружено два теста, оба успешно пройдены (2 passed).

### 3.2. Настройка Nexus

В Nexus создан репозиторий `docker-hosted` типа Docker (hosted) с HTTP-коннектором на порту 5000. Anonymous access отключён. В активные Realms добавлен Docker Bearer Token Realm, при этом сохранён Local Authenticating Realm.

![Созданный Docker-репозиторий Nexus](screenshots/task3_nexus_repository.png)

![Активные механизмы авторизации Nexus](screenshots/task3_nexus_realms.png)

Так как реестр использует HTTP, в Debian настроен файл `/etc/docker/daemon.json`:

```json
{
  "insecure-registries": [
    "nexus.local:5000",
    "127.0.0.1:5000"
  ]
}
```

После изменения конфигурации выполнены команды:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
sudo systemctl reload docker
docker info
```

В проекте GitLab в Settings → CI/CD → Variables добавлены переменные NEXUS_USER и NEXUS_PASSWORD для авторизации в Nexus. Пароль хранится в настройках GitLab, а не в исходном коде.

![Переменные авторизации CI/CD](screenshots/task3_variables.png)


### 3.3. Dockerfile

Для сборки образа создан Dockerfile. В качестве основы используется Python 3.10. Файл text_tool.py копируется в рабочую директорию /app.

```dockerfile
FROM python:3.10
WORKDIR /app
COPY text_tool.py /app/
CMD ["python"]
```

### 3.4. Итоговый пайплайн GitLab CI/CD

Файл `.gitlab-ci.yml`:

```yaml
stages:
  - test
  - build

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"
  DOCKER_REGISTRY: "nexus.local:5000"
  DOCKER_IMAGE: "$DOCKER_REGISTRY/python-lab"

test:
  stage: test
  image: python:3.10
  script:
    - pip install -r requirements.txt
    - pytest --junitxml=report.xml
  artifacts:
    paths:
      - report.xml

build_and_push:
  stage: build
  image: docker:29-cli
  variables:
    DOCKER_HOST: "unix:///var/run/docker.sock"
  script:
    - docker info
    - echo "$NEXUS_PASSWORD" | docker login "$DOCKER_REGISTRY" -u "$NEXUS_USER" --password-stdin
    - docker build -t "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA"
  needs:
    - test
  only:
    - main
    - master
```

Пайплайн состоит из двух этапов:

1. **test** — установка зависимостей, запуск тестов и сохранение XML-отчёта.
2. **build** — авторизация в Nexus, сборка Docker-образа и отправка образа в реестр. Задание build_and_push выполняется после успешного test для веток main/master.

В качестве тега используется CI_COMMIT_SHORT_SHA — короткий идентификатор коммита, позволяющий связать версию образа с исходным кодом.

### Результат выполнения пайплайна

![Итоговый пайплайн с заданиями test и build_and_push](screenshots/task3_final_pipeline.png)

![Журнал сборки и публикации Docker-образа](screenshots/task3_build_log.png)


В репозитории Nexus появился образ по адресу:

```text
nexus.local:5000/python-lab:d2551659
```

![Опубликованный Python-образ и его тег в Nexus](screenshots/task3_nexus_image.png)


## Вывод

В ходе лабораторной работы с помощью Docker Compose были развёрнуты GitLab, Nexus и GitLab Runner. Создано Python-приложение с модульными тестами, настроен автоматический пайплайн тестирования и сборки Docker-образа. После успешного выполнения тестов образ был опубликован в локальном реестре Nexus. Таким образом, процесс проверки кода, сборки и публикации приложения автоматизирован с помощью GitLab CI/CD.
