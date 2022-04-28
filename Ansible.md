- Inventory - Файл, в котором содержатся инстансы и как к ним подключиться:

    `appserver ansible_host=35.195.186.154 ansible_user=appuser ansible_private_key_file=~/.ssh/appuser`

    - Если в ansible.cfg указаны credentials для подключения, то достаточно только названия (`appserver`) и адреса (`ansible_host=..`)
    - Для указания с группой инстансов:

    ```
    app:
      hosts:
        appserver:
          ansible_host: 62.84.117.50
    db:
      hosts:
        dbserver:
          ansible_host: 84.201.175.8
    ```

- ansible.cfg - Стандартные параметры для работы ansible. 
    
    ```
    [defaults]
    inventory = ./inventory
    remote_user = appuser
    private_key_file = ~/.ssh/appuser
    host_key_checking = False
    retry_files_enabled = False
    ```

- Плейбук: что делать и как. Простой пример:
    ```
    - name: Clone
     hosts: app
     tasks:
     - name: Clone repo
     git:
     repo: https://github.com/express42/reddit.git
     dest: /home/appuser/reddit
    ```

## Роли
--- 
Роли представляют собой основной механизм группировки и переиспользования конфигурационного кода в Ansible.

Роли позволяют сгруппировать в единое целое описание конфигурации отдельных сервисов и компонент системы (таски, хендлеры, файлы, шаблоны, переменные). Роли можно затем переиспользовать при настройке окружений, тем самым избежав дублирования кода.

Ролями можно также делиться и брать у сообщества (community) в Ansible Galaxy.

`ansible-galaxy init` - создать структуру роли. Выглядит так:

![role tree](https://user-images.githubusercontent.com/53614309/165781188-709f34aa-286d-44cd-bfa4-3d69887ce662.png)

- Если в тасках есть отсылка к шаблонам, то они берутся из templates

