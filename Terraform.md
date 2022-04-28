# Блоки:
- Provider:
    ```
    provider "yandex" {
    token = "<OAuth или статический ключ сервисного аккаунта>"
    cloud_id = "<идентификатор облака>"
    folder_id = "<идентификатор каталога>"
    zone = "ru-central1-a"
    }
    ```
- resource:
    Что создать, с какими параметрами, какой образ, интерфейсы, блаблабла
    ```
	resource "yandex_compute_instance" "app" {
	  name = "reddit-app"
	  resources {
	    cores = 1
	    memory = 2
	  }
	  boot_disk {
	    initialize_params {
	      # Указать id образа созданного в предыдущем домашнем задании
	      image_id = "fd8fg4r8mrvoq6q2ve76"
	    }
	  }
	  network_interface {
	    # Указан id подсети default-ru-central1-a
	    subnet_id = "e9bem33uhju28r5i7pnu"
	    nat = true
	  }
	  metadata = {
	    ssh-keys = "ubuntu:${file("~/.ssh/yc.pub")}"
	  }
      connection {
        type = "ssh"
        host = yandex_compute_instance.app.network_interface.0.nat_ip_address
        user = "ubuntu"
        agent = false
        # путь до приватного ключа
        private_key = file("~/.ssh/yc")
      }
	  provisioner "file" {
	    source = "files/puma.service"
	    destination = "/tmp/puma.service"
	  }
	}
    ```
    - resource <из какого ресурса> <какой инстанс>
    - resources - блок с параметрами cpu и ram
    - connection - блок для определения типа подключения к инстансу
    - provisioner - что сделать после деплоя 

- outputs: отдельный .tf. 
    ```
    output "external_ip_address_app" {
    value = yandex_compute_instance.app.network_interface.0.nat_ip_address
    }
    ```
# Команды:
- `terraform plan` - запланировать изменения. Покажет, что изменится в случае apply
- `terraform apply` - применить изменения
- `terraform show` - показать текущую конфигурацию
- `terraform destroy` - удалить инстанс