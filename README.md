# Практика 5. Сборка .deb в CI, публикация в Nexus (hosted APT), проверка установки через apt

Выполнил: Бурыкин Владислав Владимирович, БСБО-22-25

## 1. Nexus 3

```bash
docker run -d --name nexus -p 8081:8081 -v nexus-data:/nexus-data --restart unless-stopped sonatype/nexus3:3.99.0
docker exec nexus cat /nexus-data/admin.password
```

При первом входе в http://<host>:8081 пройти мастер настройки и принять EULA (без этого Nexus CE отвечает 403).

## 2. GPG-ключ для подписи репозитория

```bash
gpg --batch --pinentry-mode loopback --passphrase '<PASSPHRASE>' --quick-gen-key "syspulse repo <devops@example.com>" rsa4096 sign never
gpg --armor --pinentry-mode loopback --passphrase '<PASSPHRASE>' --export-secret-keys "syspulse repo" > private.asc
mkdir -p keys
gpg --armor --export "syspulse repo" > keys/syspulse-public.asc
```

`keys/syspulse-public.asc` коммитится в репозиторий, `private.asc` — нет.

## 3. Hosted APT-репозиторий

http://<host>:8081 → Administration → Repositories → Create repository → **apt (hosted)**:

- Name: `syspulse`
- Distribution: `stable`
- Signing Key: содержимое `private.asc`, Passphrase: `<PASSPHRASE>`
- Deployment policy: `Allow redeploy`

URL для apt: `http://<host>:8081/repository/syspulse/`

## 4. Пользователь для деплоя

Security → Roles → Create role `syspulse-deployer`, privilege `nx-repository-view-apt-syspulse-*`.
Security → Users → Create user `deployer` с этой ролью.

## 5. Секреты GitHub

Settings → Secrets and variables → Actions:

| Secret | Значение |
|---|---|
| NEXUS_HOST | IP хоста с Nexus (не localhost — он должен быть доступен из контейнера) |
| NEXUS_USER | deployer |
| NEXUS_PASSWORD | пароль deployer |

## 6. Запуск

```bash
git checkout -b release
git push origin release
```

Workflow `.github/workflows/publish-deb.yml` (`runs-on: self-hosted`):
build → package (`dpkg-deb`, версия из `main.go`) → publish (Nexus) → verify (`apt-get install syspulse` в `ubuntu:22.04`) → артефакт `.deb`.

На раннере нужны `dpkg-deb`, `curl`, `docker`.
