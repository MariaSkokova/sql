# Практична робота №7 — Trivy

**Дисципліна:** «Вступ до DevOps»  
**Тема:** Сканування Docker-образу на вразливості за допомогою Trivy.

## Обраний образ

Для роботи використовується власний Dockerfile із каталогу `sql-/` (з попередньої лабораторної роботи). Він збирає застосунок Java на базі `maven:3.9-eclipse-temurin-25`.

Назва локального образу: `my-java-app:latest`.

> У завданні дозволено сканувати власний образ із лабораторної №1 або №2. Тому замість демонстраційних образів nginx/node/python/ubuntu/php сканується власний образ із цього репозиторію.

## Локальне виконання (Windows PowerShell)

Відкрийте PowerShell у корені клонованого репозиторію:

```powershell
docker images
docker build -t my-java-app:latest .\sql-
docker images
```

Повний звіт у файл:

```powershell
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image my-java-app:latest | Tee-Object -FilePath trivy_report.txt
```

Суворе сканування:

```powershell
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity CRITICAL,HIGH --exit-code 1 my-java-app:latest
$scanExitCode = $LASTEXITCODE
Write-Host "Код виходу команди: $scanExitCode"
```

Код `0` означає, що Trivy не знайшов CRITICAL/HIGH вразливостей; код `1` — що такі вразливості знайдено.

## Автоматичне сканування в GitHub Actions

Workflow `.github/workflows/trivy-scan.yml`:
1. Збирає `my-java-app:latest` із каталогу `sql-/`.
2. Виконує повне сканування Trivy та формує таблицю `trivy_report.txt`.
3. Завантажує повний звіт як artifact **trivy-full-report** (його можна завантажити на сторінці запуску workflow).
4. Виконує суворе сканування лише для `CRITICAL,HIGH` з `--exit-code 1`. Якщо такі вразливості є, job завершується помилкою — як у CI.

Запустити вручну можна у вкладці **Actions → Trivy Docker image scan → Run workflow**. Також workflow запускається після push або pull request зі змінами в `sql-/` чи самому workflow.

## Аналіз результатів і висновок

Фактичні CVE залежать від версій пакетів у базовому образі та дати сканування. Тому їх не можна достовірно вписати наперед: після запуску workflow відкрийте artifact **trivy-full-report** і заповніть таблицю нижче за найсерйознішим записом.

| Поле | Результат |
|---|---|
| Найсерйозніша CVE | Заповнити за фактичним звітом |
| Severity | CRITICAL / HIGH / MEDIUM / LOW |
| Status | fixed / affected / not-fixed (як указано Trivy) |
| Installed Version | Версія з фактичного звіту |
| Fixed Version | Версія з фактичного звіту або «не вказана» |

**Висновок (заповнити після сканування, 2–4 речення):**

«Найвищий рівень небезпеки у звіті має **[CVE-ID]** з рівнем **[SEVERITY]**. Статус виправлення: **[STATUS]**, рекомендована виправлена версія: **[FIXED VERSION / не вказана]**. Вважаю цю вразливість **[блокером / такою, що можна відкласти]**, оскільки **[коротке обґрунтування з урахуванням доступності виправлення, можливості експлуатації та використання вразливого компонента застосунком]**».

Якщо у звіті немає вразливостей, зазначте це прямо; не вигадуйте CVE чи версії.

## Що додати до здачі

- Скріншот `docker images` з `my-java-app`, тегом і розміром.
- Повний `trivy_report.txt` (artifact **trivy-full-report** або локальний файл).
- Скріншот суворого сканування з фактичним кодом виходу.
- Заповнений висновок на 2–4 речення.

**Важливо:** GitHub Actions виконує сканування у власному runner. Його результат не є скриншотом локальної команди `docker images`; для цього пункту зробіть скриншот локально після збірки образу.
