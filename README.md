# Ansible: настраиваемый сайт Nginx

Плейбук `site.yml` создаёт каталог сайта, HTML-страницу и конфигурацию Nginx
по значениям переменных `app_name`, `root_dir`, `nginx_port`, затем
перечитывает конфигурацию Nginx.

Запуск:

```bash
ansible-playbook --syntax-check site.yml
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
```

По умолчанию сайт доступен на `http://localhost:8080`.