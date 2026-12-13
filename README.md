# ЛР4. Запуск микросервисов через Jenkins

Ветка `fix/lr4` продолжает `fix/lr3`. В корне находится [Jenkinsfile](Jenkinsfile).
При запуске Jenkins получает из [fix/lr3](https://github.com/murnikan/DevOps/tree/fix/lr3) плейбук и роль `microservices`.
На целевом узле роль использует Compose из той же ветки и тег `v2.0-docker` обоих приложений.

## Подготовка Jenkins

1. Запустить Jenkins в Docker. На стенде использован образ `jenkins/jenkins:lts-jdk21`, порт `18084:8080` и постоянный каталог `/var/jenkins_home`.
2. Установить плагины Pipeline, Git и Ansible. Для отображения этапов можно установить Pipeline Stage View. На агенте Jenkins должны быть доступны Git, SSH и `ansible-playbook` в PATH. На стенде использован Ansible Core 2.17.14.
3. Подготовить узел Ubuntu с Python 3 и входом по SSH. Пользователю нужен доступ к sudo без запроса пароля. В Jenkins Credentials добавить SSH Username with private key с ID `lab-ubuntu`. Сверить отпечаток ключа узла и добавить его открытый ключ в `~/.ssh/known_hosts` пользователя агента.
4. В Jenkinsfile указать адрес узла в `LAB_HOST` и имя пользователя в `LAB_USER`. На стенде это `192.168.56.12` и `ubuntu`. Имя должно совпадать с учётной записью в Credentials.

## Запуск

Создать задачу типа Pipeline. В поле Pipeline script вставить содержимое Jenkinsfile и нажать **Build Now**.
Для запуска из Git выбрать Pipeline script from SCM, репозиторий `https://github.com/murnikan/DevOps.git`, ветку `*/fix/lr4` и путь `Jenkinsfile`.

| Этап | Тег Ansible | Действия на узле Ubuntu |
| --- | --- | --- |
| Prepare environment | `deploy` | Установка Docker Engine, Buildx и Compose, запуск службы Docker, клонирование Frontend, Backend и DevOps в `/opt/microservices` |
| Start applications | `start` | Сборка образов и запуск через Docker Compose, проверка HTTP 200 от `/api/data` и вывод состояния контейнеров |

Оба этапа вызывают шаг плагина `ansiblePlaybook` с [playbook.yml](ansible/playbook.yml) и [инвентарём](ansible/inventory/stend1/hosts).
В Console Output должны быть два вызова `[Pipeline] ansiblePlaybook`, два итога с `failed=0` и строка `Finished: SUCCESS`.

Открыть `http://192.168.56.12:8082/` из сети стенда. При пробросе порта VirtualBox `18082 → 8082` на хосте доступен адрес `http://127.0.0.1:18082/`. Отправить строку, обновить страницу и нажать «Получить данные». Backend хранит записи в `/opt/microservices/DevOps/backend-data/data.txt` на узле Ubuntu.
