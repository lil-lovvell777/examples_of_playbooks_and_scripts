# FreeIPA Ansible: мастер + ввод клиентов в домен

Проект автоматизирует:
1) Развёртывание **FreeIPA Master** (с опциональным встроенным DNS).
2) Ввод Linux-серверов в домен FreeIPA (SSSD, Kerberos, PAM).


# Требования

- ОС: RHEL/Rocky/Alma/Fedora для сервера и клиентов.
- Корректные FQDN у всех хостов ( `hostname -f` ).
- DNS/записи на мастер/клиенты; NTP/время синхронизировано.
- Ansible 2.14+.


# Установка коллекции в bash
ansible-galaxy collection install -r freeipa_requirements.yml

# Примечание FreeIPA сервер/клиенты — RHEL/Rocky/Alma/Fedora. У всех корректный FQDN ( hostname -f ), DNS и NTP.

# freeipa_vault/secrets.yml (ЗАШИФРОВАТЬ через ansible-vault) ansible-vault encrypt freeipa_vault/secrets.yml

# freeipa_playbooks/ipa_clients.yml — ввод клиентов в домен (rolling)

# Запуск

# Развёртывание мастера:

# ansible-playbook freeipa_playbooks/ipa_master.yml --ask-vault-pass

# Ввод клиентов в домен:

# ansible-playbook freeipa_playbooks/ipa_clients.yml --ask-vault-pass

# Валидация

# На клиенте:

# echo '<admin_password>' | kinit admin
# klist
# getent passwd admin@domain.local

# На мастере:

# ipa host-find
# ipa user-add testuser --first Test --last User --password

# Частые проблемы:

# FQDN/DNS: самая частая причина. Проверьте A/PTR записи, hostname -f.

# Время: Kerberos не терпит дрейфа. Убедитесь, что NTP работает.

# Firewall: откройте порты 53(udp/tcp), 80, 443, 88(udp/tcp), 464(udp/tcp), 389, 636, 123(udp).

# SELinux: по умолчанию поддерживается, но читайте логи auditd при кастомных настройках.

# Перед стартом проверь DNS: **мастер и клиенты должны резолвиться по FQDN в обе стороны**.  

# Следи за временем (NTP/Chrony), иначе Kerberos не даст тикет.  

# Если DNS внешний — можно оставить `ipa_setup_dns: false` и просто прописать IPA как KDC/REALM.