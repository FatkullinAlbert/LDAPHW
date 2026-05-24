# LDAPHW
Домашнее задание на тему "Работа с LDAP"
Задание:
Что нужно сделать?
Установить FreeIPA
Написать Ansible-playbook для конфигурации клиента
Дополнительное задание
3)* Настроить аутентификацию по SSH-ключам
4)** Firewall должен быть включен на сервере и на клиентеДля начала устанавливаем сервисы для выполнения нашего ДЗ: Vagrant, Ansible, Virtualbox
Установка Vagrant:
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant
Установка Ansible:
apt install software-properties-common
add-apt-repository --yes --update ppa:ansible/ansible
apt install ansible
Установка Virtualbox:
apt install virtualbox
После установки пишем наши скрипты и Vagrantfile.
Делаем запуск и проверяем работу.
Создание тестового пользователя на сервере
vagrant ssh ipa.otus.lan
sudo -i
kinit admin
ipa user-add otus-user --first=Otus --last=User --password
ssh-keygen -t rsa -b 2048 -f /tmp/otus-user-key -N ""
ipa user-mod otus-user --sshpubkey="$(cat /tmp/otus-user-key.pub)"
Аутентификация по паролю (Kerberos)
На клиенте (например, client1):
vagrant ssh client1.otus.lan
kinit otus-user
klist
Аутентификация по SSH-ключу (доп. задание)
С хостовой машины или прямо с клиента, используя сохранённый приватный ключ:
ssh -i /tmp/otus-user-key otus-user@localhostПроверка брандмауэра
sudo ufw status verbose
Всё работает – задание выполнено.
