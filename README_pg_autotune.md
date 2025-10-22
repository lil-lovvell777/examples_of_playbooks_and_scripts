# Как это работает

Ansible собирает ansible_facts.memtotal_mb → считает:

	- shared_buffers = 25% RAM,

	- effective_cache_size = 75% RAM,

	- maintenance_work_mem = min(5% RAM, 2GB),

	- work_mem ≈ (25% RAM / max_connections) в пределах 4–64MB.

Подставляет расчёты в шаблон postgresql.conf.j2.

Кладёт конфиг в корректный путь для вашей ОС.

Перезапускает сервис.

# Запуск:

	- ansible-playbook -i hosts.ini pg_autotune_playbook/install_and_tune_postgres.yml


# Переопределить версию/коннекты:

	- ansible-playbook -i hosts.ini playbooks/install_and_tune_postgres.yml \
		-e pg_version=16 -e pg_max_connections=300

# Примечания из практики

	- На Debian/Ubuntu путь к postgresql.conf зависит от версии (/etc/postgresql/<ver>/main/…). Плейбук уже учитывает.

	- На RHEL/Alma/Rocky пакет postgresql-server создаёт data в /var/lib/pgsql/data; если используете PGDG, адаптируйте пакеты/сервис (например, postgresql{{pg_version}}-server и postgresql-{{pg_version}}).

	- Эти настройки консервативны и безопасны для общего назначения. Для OLTP/OLAP можно добавить расчёты random_page_cost, effective_io_concurrency, max_worker_processes и т.д.

	- Хотите хранить кастомные настройки отдельно — кладите файлы в {{ data_dir_path }}/conf.d/*.conf (я включил include_dir).