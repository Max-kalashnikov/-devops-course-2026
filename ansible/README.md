# Ansible deployment

Практическая работа 11 — Калашников Максим, ЭФБО-10-24.

Управляющий узел: Ubuntu 24.04 в отдельном WSL1-дистрибутиве `devops-control`.
Проект находится в `/home/control/devops-course-2026/ansible`, в файловой системе Linux.
Управляемый узел: существующая VirtualBox VM `devops-vm`, Host-only `192.168.56.101`, SSH 22.
Проверенный публичный образ из работы 10 задан полным SHA в `group_vars/all.yml`.

## Подготовка

Сохраните текущую VM отдельным снимком перед восстановлением `01-clean-install`.
Для работ 5–10 в нашем стенде сохранён `08-before-ansible`.
После восстановления чистого снимка используйте student и порт 22.
Нужны Ansible core 2.16+, sshpass и OpenSSH client на управляющем узле.

```bash
cd ~/devops-course-2026
ansible-galaxy collection install -r ansible/requirements.yml
cd ansible
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory --graph
ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
ansible-playbook site.yml --syntax-check
```

Сверьте ключ SSH-хоста через доверенную консоль VM и добавьте его в known_hosts.
Существующий закрытый ключ `~/.ssh/devops_vm` хранится только в домашнем каталоге управляющего узла с правами 0600; открытый ключ расположен рядом.
Пароли и закрытые ключи в репозиторий не включаются.

## Запуск

```bash
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ssh -i ~/.ssh/devops_vm devops@192.168.56.101 'whoami && sudo -n true && echo sudo-ok'
ansible all -m ping
ansible-playbook site.yml
curl --fail http://192.168.56.101/health
ansible-playbook verify.yml
```

Первый запуск вводит пароль student; последующие работают от devops по ключу и NOPASSWD sudo.
Учебная политика NOPASSWD:ALL означает полный административный доступ ключа; в промышленной среде права нужно ограничивать.

Роли: base проверяет Ubuntu и ставит официальный Docker; ssh создаёт devops, ключ, sudo и UFW; nginx настраивает proxy HTTP; app загружает готовый образ и проверяет /health.
Порт 5000 опубликован только на 127.0.0.1, клиент обращается к Nginx на 80.
TLS в этой работе повторно не настраивается.
force_handlers=True обеспечивает выполнение уведомлённых SSH/Nginx handlers при отказе поздней задачи.

Повторный неизменённый site.yml и read-only verify.yml должны давать changed=0.
Если после сбоя bootstrap ключ и sudo уже установлены, повторяйте через prod.ini.

## Эксперименты

Drift: удалить только учебный контейнер devops-ci-app и изменить upstream Nginx на 5001; получить 502; восстановить одним site.yml.
Неверная версия: временно задать app_tag из 40 нулей. Pull должен упасть до изменения работающего контейнера. Вернуть файл из Git и повторить site.yml.
Read-only audit: запустить verify.yml дважды, затем остановить контейнер и подтвердить failed audit. Восстановить site.yml.

На Windows вход в управляющую систему:

```powershell
wsl -d devops-control -u control
```

Снимок 08-before-ansible сохраняет прежние HTTPS-сайты и контейнеры. Возврат к нему выполняется при выключенной VM; настройки текущей практики сохраняйте отдельным снимком перед таким переключением.
