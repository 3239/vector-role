Role Name
=========

Ansible роль для установки и настройки агента сбора и маршрутизации логов [Vector](https://vector.dev/). Роль скачивает бинарный дистрибутив Vector с GitHub, распаковывает его, разворачивает конфигурационные файлы с помощью Jinja2-шаблонов и настраивает автозапуск через systemd.

Requirements
------------

- Ansible 2.10 или выше
- Целевой хост: Ubuntu 20.04 (focal), 22.04 (jammy) или 24.04 (noble)
- Права `sudo` на целевом хосте
- Доступ в интернет для скачивания дистрибутива Vector с GitHub releases
- Утилита `tar` должна быть установлена на целевом хосте (установлена по умолчанию в Ubuntu)

Role Variables
--------------

Все переменные определены в `defaults/main.yml` и могут быть переопределены на уровне плейбука или инвентаря.

| Переменная | Описание | Значение по умолчанию |
|------------|----------|-----------------------|
| `vector_version` | Версия Vector для скачивания | `"0.34.0"` |
| `vector_arch` | Архитектура целевой системы для бинарника | `"x86_64-unknown-linux-gnu"` |
| `vector_install_dir` | Базовая директория установки Vector | `"/opt/vector"` |

Бинарный файл помещается в `{{ vector_install_dir }}/bin/vector`. Конфигурационные файлы разворачиваются в `/etc/vector/vector.toml` и `/etc/systemd/system/vector.service`.

Внутренние переменные (которые не рекомендуется переопределять) хранятся в `vars/main.yml` и в данный момент пусты.

Dependencies
------------

Внешних зависимостей от других ролей нет. Роль полностью самодостаточна и может использоваться независимо.

Example Playbook
----------------

```yaml
- hosts: vector
  become: true
  roles:
    - role: vector-role
      vector_version: "0.34.0"
      vector_arch: "x86_64-unknown-linux-gnu"
      vector_install_dir: "/opt/vector"
```

Minimal Example
----------------
```yaml
- hosts: vector
  become: true
  roles:
    - vector-role
```

License
-------

MIT

Author Information
------------------

Kristina Filimonova - Netology student.
