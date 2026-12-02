# Skazka Training Skills

Три русскоязычных скилла для адаптации сотрудников, разработки учебных материалов по регламентам и проверки курсов перед выпуском.

| Скилл | Результат |
| --- | --- |
| [`skazka-onboarding`](skills/skazka-onboarding/SKILL.md) | Маршрут адаптации по роли и лист наблюдения для наставника |
| [`skazka-regulation-training`](skills/skazka-regulation-training/SKILL.md) | Памятка, практический кейс и вопросы на основе предоставленного регламента |
| [`skazka-lms-release-check`](skills/skazka-lms-release-check/SKILL.md) | Чек-лист приёмки курса и протокол проверок в iSpring или другой LMS |

Скиллы содержат инструкции в формате Agent Skills. Для работы с конкретным курсом или регламентом предоставьте клиенту свои исходные материалы. Для выполнения приёмочных проверок нужен доступ к тестовому курсу и отчёту LMS.

## Установка в Codex

Для команды установки нужны Codex, Node.js 22.20 или новее, npm с `npx` и доступ к GitHub. Выполните в терминале:

```sh
npx --yes skills add worodor94-coder/skazka-training-skills --global --agent codex --skill skazka-onboarding skazka-regulation-training skazka-lms-release-check --copy --yes
```

Откройте сессию Codex и укажите имя скилла в запросе, например: «Используй `$skazka-onboarding` и составь план первой недели для сотрудника гостевой службы». В CLI и IDE список скиллов можно открыть командой `/skills`.

Для ручной установки скачайте репозиторий и скопируйте каждую папку из `skills/` целиком в `~/.agents/skills/`. Если скиллы не появились, перезапустите Codex. [Руководство Codex](https://learn.chatgpt.com/docs/build-skills)

## Установка в Claude

Для команды установки нужны Claude Code, Node.js 22.20 или новее, npm с `npx` и доступ к GitHub. Выполните в терминале:

```sh
npx --yes skills add worodor94-coder/skazka-training-skills --global --agent claude-code --skill skazka-onboarding skazka-regulation-training skazka-lms-release-check --copy --yes
```

Откройте сессию Claude Code и введите `/skazka-onboarding`, `/skazka-regulation-training` или `/skazka-lms-release-check`. Передайте роль, регламент или параметры курса в зависимости от задачи.

Для ручной установки скачайте репозиторий и скопируйте каждую папку из `skills/` целиком в `~/.claude/skills/`. Этот пользовательский каталог относится к локальному Claude Code. [Руководство Claude Code](https://code.claude.com/docs/en/skills)
