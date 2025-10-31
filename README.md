## Кейс 1
* Устанавливаем openssh
```bash
sudo apt install openssh-server
```
![alt text](images/image.png)
* Запускаем и проверяем статус
```bash
sudo service ssh start
```
```bash
sudo service ssh status
```
![alt text](images/image-1.png)

## Кейс 2
* Подключаемся по ssh к удаленному серверу (в моем случае IP 172.17.0.2, пользователь user)
```bash
ssh user@172.17.0.2
```
![alt text](images/image-3.png)

## Кейс 3
* Создаем файл и копируем его на удаленный сервер
```bash
touch test_file.txt && scp ./test_file.txt user@172.17.0.2:/home/user
```
#### На локальной машине:
![alt text](images/image-4.png)

#### На удаленном сервере:
![alt text](images/image-5.png)

* Переименуем файл на удаленном сервере
```bash
mv test_file.txt test_from_remote.txt
```
![alt text](images/image-6.png)
* Скопируем на локальной машине
```bash
scp user@172.17.0.2:/home/user/test_from_remote.txt ./
```
![alt text](images/image-7.png)
![alt text](images/image-8.png)

## Кейс 4
* Ключи уже ранее были сгенерированы
```
ls -la ./.ssh
```
![alt text](images/image-9.png)
* Копирование ключей
```bash
ssh-copy-id user@172.17.0.2
```
```bash
ssh user@172.17.0.2
```
![alt text](images/image-10.png)
* Добавленный pub ssh ключ в authorized_keys
```bash
cat ./.ssh/authorized_keys
```
![alt text](images/image-11.png) 
