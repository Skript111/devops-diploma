# Итоговая работа: «Базовая DevOps-инфраструктура в Yandex.Cloud»

Демонстрация упрощённого DevOps-цикла для тестового веб-приложения:
инфраструктура как код (Terraform) → настройка ВМ (Ansible) → контейнеризация (Docker)
→ CI/CD (GitHub Actions) → публикация образа в Yandex Container Registry → автодеплой на ВМ.

Автор: **Евгений Шичков** (Skript111)

---

## 1. Репозитории и ссылки

| Репозиторий | Назначение |
|---|---|
| [yc-terraform](https://github.com/Skript111/yc-terraform) | Terraform: VPC, подсеть, security group, ВМ, Container Registry, S3-backend состояния |
| [yc-ansible](https://github.com/Skript111/yc-ansible) | Ansible: установка Docker + Compose, каталог приложения, скрипт логина в реестр |
| [devops-app](https://github.com/Skript111/devops-app) | Тестовое приложение (nginx), `Dockerfile`, `compose.yaml`, CI/CD (GitHub Actions) |
| [devops-diploma](https://github.com/Skript111/devops-diploma) | Этот документ — описание архитектуры и инструкция по развёртыванию |

- Docker-образ: **`cr.yandex/crpkt5uc3kb5s3vg4ftn/devops-app:latest`**
  (теги `latest` и `sha-<короткий SHA коммита>`)
- Реестр: [Yandex Container Registry, id `crpkt5uc3kb5s3vg4ftn`](https://console.yandex.cloud/folders/b1g1teu6a5mcefnl6b8p/container-registry/registries/crpkt5uc3kb5s3vg4ftn)
- Приложение после деплоя: **http://51.250.86.16/** (`/healthz` → `ok`)

---

## 2. Архитектура

```mermaid
flowchart LR
    dev[Разработчик] -->|git push в main| gh["GitHub: Skript111/devops-app"]
    gh -->|"GitHub Actions: build & push"| reg[("Yandex Container Registry<br/>cr.yandex/crpkt5uc3kb5s3vg4ftn<br/>devops-app")]
    gh -->|"GitHub Actions: deploy по SSH"| vm["Yandex Compute: diploma-vm<br/>ru-central1-a · 51.250.86.16"]
    vm -->|"docker compose pull"| reg
    user[Пользователь] -->|"HTTP :80"| vm

    tf["yc-terraform (Terraform)"] -->|создаёт| vpc["VPC diploma-net<br/>подсеть 10.10.0.0/24, SG diploma-sg"]
    tf --> vm
    tf --> reg
    tf -->|state| s3[("Object Storage<br/>skript111-tfstate")]
    ans["yc-ansible (Ansible)"] -->|"SSH: docker, compose, cr-login.sh"| vm
```

### Облачные ресурсы (создаются Terraform)

| Ресурс | Имя / ID | Комментарий |
|---|---|---|
| Каталог | `ips` (`b1g1teu6a5mcefnl6b8p`) | существующий каталог в облаке `b1gq9shp3gsvji5eo47v` |
| VPC-сеть | `diploma-net` (`enplgu9faqq79j6iugn5`) | своя сеть проекта |
| Подсеть | `diploma-subnet` (`e9brj7r3ep84bkrvcqgb`) | `ru-central1-a`, `10.10.0.0/24` |
| Security group | `diploma-sg` (`enp7cmoddm5mojjejh53`) | ingress TCP 22/80/443 из `0.0.0.0/0`, egress ANY |
| ВМ | `diploma-vm` (`fhml7n9a731dcks94f6b`) | Ubuntu 24.04, `standard-v3`, 2 vCPU × 20 %, 1 ГБ RAM, 10 ГБ SSD, публичный IP |
| Container Registry | `diploma-registry` (`crpkt5uc3kb5s3vg4ftn`) | образы приложения |
| Сервисный аккаунт ВМ | `diploma-vm` (`ajejatv33vg5e7a5vdr8`) | роль `container-registry.images.puller` |
| Сервисный аккаунт CI | `diploma-ci` (`ajeafrajaicotc8kb7sn`) | роль `container-registry.images.pusher` |
| S3-backend состояния | бакет `skript111-tfstate` | создаётся один раз при bootstrap, версионирование включено |

### Как работает CI/CD

1. **push в любую ветку** → job `build`: сборка Docker-образа, публикация в Container Registry
   (`sha-<7 символов SHA>` + `latest`).
2. **push в `main`** → job `deploy`: копирует `compose.yaml` на ВМ (`/opt/app`), логинится в реестр
   IAM-токеном сервисного аккаунта ВМ из metadata, `docker compose pull && up -d`,
   smoke-тест `curl /healthz`.
3. Секреты (`YC_SA_KEY_JSON`, `VM_HOST`, `VM_USER`, `VM_SSH_KEY`) хранятся только
   в GitHub Secrets, в коде и на ВМ ключей нет.

---

## 3. Принятые решения

| Решение | Почему так |
|---|---|
| **Terraform + S3-backend в Object Storage** | состояние не на локальной машине, инфраструктура воспроизводима с любой машины; бакет и сервисный аккаунт Terraform создаются один раз (bootstrap), всё остальное — в коде |
| **Отдельный сервисный аккаунт `diploma-tf` для Terraform** | принцип наименьших привилегий: у пользователя свои права, у Terraform — роли на каталог; ключ лежит вне репозитория (`~/.yc/`) |
| **Своя сеть `diploma-net` вместо default** | вся инфраструктура описана кодом, ничего не зависит от ручных действий в консоли. Квота `vpc.networks.count = 2` — пришлось удалить старые сети `default`/`default1`, которые занимали обе квоты |
| **Security group `diploma-sg`** | явные правила: SSH (нужен CI-раннерам с динамическими IP), HTTP/HTTPS; всё остальное закрыто. Egress — любой, нужен для `docker pull` и `apt` |
| **ВМ: `standard-v3`, 2×20 % vCPU, 1 ГБ RAM, 10 ГБ SSD** | минимальная конфигурация, которой достаточно для Docker + nginx; экономия гранта |
| **Docker ставится Ansible, а не cloud-init** | отдельный репозиторий `yc-ansible`, playbook идемпотентен и переиспользуем для парка ВМ; cloud-init в Terraform не используется намеренно |
| **Логин в реестр на ВМ — IAM-токен из metadata** | на ВМ не хранится ни одного секрета: скрипт `cr-login.sh` получает токен сервисного аккаунта ВМ (`169.254.169.254`) и делает `docker login --username iam` |
| **Пуш из CI — по JSON-ключу сервисного аккаунта `diploma-ci`** | стандартный способ авторизации в Container Registry из CI: `docker login --username json_key`, ключ в GitHub Secrets |
| **Yandex Container Registry (а не Docker Hub)** | образы рядом с инфраструктурой, доступ через IAM, без внешних аккаунтов |
| **Деплой по SSH из GitHub Actions** | без лишних зависимостей: `scp compose.yaml` + `ssh … docker compose pull/up`; smoke-тест `/healthz` прямо в пайплайне |
| **Публичный IP динамический** | статический IP тарифицируется отдельно; при пересоздании ВМ меняется — достаточно обновить секрет `VM_HOST` |

### Особенность: блокировка публичных IP внешними провайдерами

При развёртывании выяснилось, что часть публичных адресов Yandex Cloud недоступна по TCP
снаружи (ICMP проходит, TCP 22/80/443 — timeout), хотя внутри облака и из Cloud Shell
ВМ доступна. Поддержка Yandex Cloud подтвердила: фильтрация происходит за пределами облака,
на стороне операторов связи (соответствующий запрос в ТП был оформлен и разобран).

Обходной путь: сменить публичный IP у ВМ (без пересоздания ВМ):

```bash
yc compute instance remove-one-to-one-nat --name diploma-vm --network-interface-index 0
yc compute instance add-one-to-one-nat    --name diploma-vm --network-interface-index 0
yc compute instance get --name diploma-vm --format json   # посмотреть новый адрес
```

После получения «рабочего» адреса обновить секрет `VM_HOST` в GitHub и `terraform apply`
(обновятся outputs). В проекте работает адрес `51.250.86.16`. Если нужен неизменный IP —
его можно сделать статическим (тарифицируется, см. документацию Yandex Cloud).

---

## 4. Как развернуть с нуля

Предварительно: аккаунт Yandex Cloud с активным платёжным аккаунтом, установлены
`terraform` ≥ 1.6, `yc` CLI (авторизован), `git`, SSH-клиент; для Ansible — WSL/Linux
или GitHub Actions.

### Шаг 0. Ключ SSH для ВМ

```bash
ssh-keygen -t ed25519 -f ~/.ssh/yc_diploma -C "yc-diploma"
```

### Шаг 1. Bootstrap (один раз): сервисный аккаунт Terraform, ключи, бакет состояния

```bash
# 1.1 сервисный аккаунт для Terraform
yc iam service-account create --name diploma-tf --description "Terraform service account (diploma)"
SA_ID=$(yc iam service-account list --format json | jq -r '.[] | select(.name=="diploma-tf") | .id')

# 1.2 роли: управление ресурсами каталога + доступ к бакету состояния
yc resource-manager folder add-access-binding <FOLDER_ID> --role admin        --subject serviceAccount:$SA_ID
yc resource-manager folder add-access-binding <FOLDER_ID> --role storage.admin --subject serviceAccount:$SA_ID

# 1.3 авторизованный ключ для Terraform-провайдера
mkdir -p ~/.yc
yc iam key create --service-account-id $SA_ID --description "terraform provider key" --output ~/.yc/diploma-tf-key.json

# 1.4 статический ключ для S3-backend
yc iam access-key create --service-account-id $SA_ID --description "terraform s3 backend" --format json > ~/.yc/diploma-tf-s3key.json
jq '{access_key_id: .access_key.key_id, secret: .secret}' ~/.yc/diploma-tf-s3key.json

# 1.5 бакет под terraform state (имя должно быть глобально уникальным — замените на своё)
yc storage bucket create --name skript111-tfstate --default-storage-class standard --max-size 1073741824
yc storage bucket update skript111-tfstate --versioning versioning-enabled
```

> Если при `terraform apply` возникает `Quota limit vpc.networks.count exceeded` —
> в облаке уже 2 сети (квота = 2). Удалите лишнюю сеть
> (`yc vpc network delete --id <id>` предварительно удалив её подсети).

### Шаг 2. Инфраструктура (Terraform)

```bash
git clone https://github.com/Skript111/yc-terraform.git && cd yc-terraform
cp terraform.tfvars.example terraform.tfvars   # подставьте свои cloud_id / folder_id / zone

export YC_SERVICE_ACCOUNT_KEY_FILE=~/.yc/diploma-tf-key.json
export AWS_ACCESS_KEY_ID=<access_key_id из шага 1.4>
export AWS_SECRET_ACCESS_KEY=<secret из шага 1.4>

terraform init
terraform plan -out=tfplan
terraform apply tfplan
terraform output          # vm_external_ip, registry_id, vm_ssh_command, ci_service_account_id
```

Проверка: `ssh -i ~/.ssh/yc_diploma ubuntu@<vm_external_ip>`.

### Шаг 3. Ключ для CI

```bash
yc iam key create --service-account-id <ci_service_account_id из terraform output> \
  --description "GitHub Actions CI key" --output ~/.yc/diploma-ci-key.json
```

### Шаг 4. Подготовка ВМ (Ansible)

```bash
git clone https://github.com/Skript111/yc-ansible.git && cd yc-ansible
cp inventory/hosts.example.yml inventory/hosts.yml   # вписать IP ВМ и путь к ключу
ansible-playbook playbooks/docker.yml
```

Ansible ставит Docker Engine + Compose plugin из официального репозитория Docker, добавляет
`ubuntu` в группу `docker`, создаёт `/opt/app` и `/usr/local/bin/cr-login.sh`.
Альтернатива — запустить workflow `Ansible — подготовка ВМ` в GitHub Actions
(нужны секреты `VM_HOST`, `VM_USER`, `VM_SSH_KEY`).

### Шаг 5. Секреты и CI/CD

В репозитории `devops-app` → Settings → Secrets and variables → Actions добавить:

| Секрет | Значение |
|---|---|
| `YC_SA_KEY_JSON` | содержимое `~/.yc/diploma-ci-key.json` (весь JSON) |
| `VM_HOST` | публичный IP ВМ (`terraform output vm_external_ip`) |
| `VM_USER` | `ubuntu` |
| `VM_SSH_KEY` | приватный ключ `~/.ssh/yc_diploma` |

После этого достаточно `git push` в `main` — образ соберётся, запушится в реестр, задеплоится.
(Идентификатор реестра в workflow — `REGISTRY_ID` в `env`: при своём реестре поправьте его.)

### Шаг 6. Проверка

```bash
curl -I http://<vm_external_ip>/           # 200 OK
curl    http://<vm_external_ip>/healthz    # ok
curl    http://<vm_external_ip>/           # страница «DevOps диплом: Евгений Шичков» + версия сборки
```

### Шаг 7. Удаление / повторное развёртывание

```bash
cd yc-terraform && terraform destroy
```

`terraform destroy` удаляет ВМ, диск, сеть, подсеть, SG, Container Registry и сервисные аккаунты.
Bootstrap-ресурсы (SA `diploma-tf`, его ключи и бакет состояния) остаются — их можно удалить
вручную (`yc iam service-account delete diploma-tf`, `yc storage bucket delete skript111-tfstate`).
Повторное развёртывание — с шага 2 (bootstrap уже сделан).

> Экономия гранта: после проверки работы удаляйте ВМ и реестр (`terraform destroy`),
> т.к. они тарифицируются по часам.

---

## 5. Что где лежит

```
yc-terraform/   versions.tf providers.tf variables.tf network.tf iam.tf registry.tf
                instance.tf outputs.tf terraform.tfvars.example README.md
yc-ansible/     ansible.cfg inventory/ playbooks/docker.yml .github/workflows/ansible.yml README.md
devops-app/     site/index.html nginx/default.conf Dockerfile .dockerignore compose.yaml
                .github/workflows/ci-cd.yml README.md
devops-diploma/ README.md (этот файл)
```

---

## 6. Как проверить работу (чек-лист эксперту)

Все репозитории публичные, доступ к облаку Yandex Cloud не требуется.

1. **Приложение работает.** Открыть <http://51.250.86.16/> — страница «DevOps диплом: Евгений Шичков»,
   внизу её — версия сборки (`sha-…`). Health-check: <http://51.250.86.16/healthz> → `ok`.
2. **Инфраструктура в Terraform.** Репозиторий [`yc-terraform`](https://github.com/Skript111/yc-terraform):
   `network.tf` (VPC + подсеть + security group), `instance.tf` (ВМ, SSH-ключ через metadata),
   `registry.tf`, `iam.tf` (сервисные аккаунты и роли), `versions.tf` (S3-backend состояния), `outputs.tf`;
   инструкция по bootstrap и развёртыванию — в README репозитория и в разделе 4 выше.
   `terraform plan -destroy` показывает `Plan: 0 to add, 0 to change, 9 to destroy` — инфраструктура
   удаляется Terraform'ом (ВМ пересоздавалась Terraform'ом в ходе работы).
3. **Ansible.** Репозиторий [`yc-ansible`](https://github.com/Skript111/yc-ansible):
   `playbooks/docker.yml` — Docker Engine + Compose plugin, каталог `/opt/app`, скрипт `cr-login.sh`,
   проверка `docker version` / `docker compose version` / тестовый контейнер `hello-world`.
   Успешный прогон: [Actions run 52256685867](https://github.com/Skript111/yc-ansible/actions/runs/52256685867).
4. **Контейнеризация и образ.** Репозиторий [`devops-app`](https://github.com/Skript111/devops-app):
   `Dockerfile` (nginx + статика + HEALTHCHECK), `compose.yaml`, `nginx/default.conf`, `site/index.html`.
   Сборка и публикация образа — в логах job `build` (шаги «Login to Yandex Container Registry»,
   «Build Docker image», «Push image to Yandex Container Registry»), например
   [run 52266274352](https://github.com/Skript111/devops-app/actions/runs/52266274352).
   Фактический результат публикации — список образов реестра:

   ```
   $ yc container image list --registry-id crpkt5uc3kb5s3vg4ftn
   | crp9a48ptrfb5n7ll1aj | 2026-12-28 09:29:56 | crpkt5uc3kb5s3vg4ftn/devops-app | latest, sha-3b7c1fa | 27.2 MB |
   | crpc8119l3eaqhf03t0n | 2026-12-28 09:18:34 | crpkt5uc3kb5s3vg4ftn/devops-app | sha-d116a25         | 27.2 MB |
   ```

   > Анонимный `docker pull` из Yandex Container Registry невозможен: доступ закрыт IAM
   > (роль `container-registry.images.puller` у сервисного аккаунта ВМ). Поэтому проверка —
   > по логам CI (`docker push`, digest образа) и списку выше; работающий контейнер на ВМ
   > запущен именно из `cr.yandex/crpkt5uc3kb5s3vg4ftn/devops-app:latest`.

5. **CI/CD.** `devops-app/.github/workflows/ci-cd.yml`: job `build` (на любой push — сборка и публикация
   в реестр с тегами `sha-<7>` и `latest`) и job `deploy` (на push в `main` — `scp compose.yaml`,
   `docker compose pull && up -d`, smoke-тест `/healthz`). После push в `main` версия сборки на странице
   меняется: последний коммит `3b7c1fa` → на странице `sha-3b7c1fa`.
6. **Секреты.** `YC_SA_KEY_JSON`, `VM_HOST`, `VM_USER`, `VM_SSH_KEY` хранятся только в GitHub Secrets
   (в логах маскируются `***`); в коде и в истории git ключей нет (`*.tfvars`, ключи, `.env` — в `.gitignore`).

### Скриншоты и логи

Приложение после деплоя — <http://51.250.86.16/> (страница, версия сборки `sha-3b7c1fa`):

![Приложение: страница «DevOps диплом: Евгений Шичков»](docs/img/app.png)

Прогоны CI/CD в GitHub Actions (все успешные):

![Список прогонов CI/CD](docs/img/actions-list.png)

Последний прогон CI/CD — job'ы `Build & push Docker image` и `Deploy to VM`:

![Прогон CI/CD: build + deploy](docs/img/actions-run.png)

Прогон Ansible — `ansible-playbook playbooks/docker.yml`:

![Прогон Ansible](docs/img/actions-ansible.png)

Текстовые логи прогонов (читаются без входа в GitHub):
- [docs/logs/ci-cd-run-52266274352.log](docs/logs/ci-cd-run-52266274352.log) — `docker login` → `Login Succeeded`,
  сборка, `docker push` (digest для `sha-3b7c1fa` и `latest`), на ВМ: `docker compose pull` → `Recreated` →
  smoke-тест `curl /healthz` → `ok`, `docker compose ps` → `devops-app ... Up (healthy)`;
- [docs/logs/ansible-run-52256685867.log](docs/logs/ansible-run-52256685867.log) — установка Docker Engine и
  Compose plugin, запуск `hello-world`, проверка `docker version` / `docker compose version`.

