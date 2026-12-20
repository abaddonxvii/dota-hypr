# Dota Hypr · вход для нового ИИ

Набор пользовательских настроек рабочего стола и терминала. Входом служат отдельные файлы конфигурации, а не единая сборка приложения.

**Стек** · Hyprland · Waybar · Lua · Kitty · Rofi · Neovim · Zsh

Сначала сверь [правила](../../AGENTS.md), ветку и SHA. Затем прочти [итог](AI_SESSION_HANDOFF.md), [решения](AI_MEMORY.md) и [открытый вопрос](AI_CURRENT_TASKS.md). Если доступен только GitHub, укажи это в отчёте. [Один запрос для копирования](AI_BOOTSTRAP_PROMPT.md).

## Где искать

- [dot_config/hypr/hyprland.lua](../../dot_config/hypr/hyprland.lua) — Конфигурация композитора.
- [dot_config/waybar/config.jsonc](../../dot_config/waybar/config.jsonc) — Модули панели и выбор выхода.
- [dot_config/waybar/style.css](../../dot_config/waybar/style.css) — Внешний вид панели.
- [dot_config/kitty/kitty.conf](../../dot_config/kitty/kitty.conf) — Терминал.
- [dot_config/rofi](../../dot_config/rofi) — Меню и темы.
- [dot_config/nvim/init.lua](../../dot_config/nvim/init.lua) — Инициализация редактора.
- [dot_config/fastfetch](../../dot_config/fastfetch) — Информация об окружении.
- [dot_zshrc](../../dot_zshrc) — Настройки оболочки.

## Границы

Не выполняй содержимое dot_zshrc, скрипты автозапуска или команды панели при приёмке. Не перезапускай активную графическую сессию.

[Порядок проверок](AI_WORKFLOWS.md) · [Машиночитаемый снимок](PROJECT_CONTEXT.json)

[Сценарий проверки и передача результата](AI_CONTINUATION.md)

## Быстрая передача

[Три уровня контекста](CONTEXT_GUIDE.md) · [Предложения и решения](DECISION_LOG.md) · [Как описать изменение](COMMIT_GUIDE.md). Сначала читай краткую сводку. Подробности открывай по задаче. Не считай предложенный сценарий назначенной задачей.

Для локальной проверки по отдельному заданию используй `python3 -IB tools/check_context.py` из корня проверенной копии. Скрипт проверяет документы и пути в индексе без сетевого доступа. Ссылки на внешние сайты и заголовки не проверяются. Шаблон `.github/context-check.yml.example` не активирован. Шаблоны обращений и PR в этой ветке доступны как файлы.

[Готовность к выпуску и проверка изменений](READINESS.md)

[Восстановление и совместимость](RECOVERY.md)
