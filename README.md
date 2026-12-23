# Настройка SSH-доступа к GitHub

**Кострюков Илья** · Программная инженерия · 23.12.2026  
Преподаватель — Михаил Меркушов  
[Репозиторий работы](https://github.com/ikostryukov/github-ssh-lab)

Цель работы — настроить доступ к GitHub по SSH на macOS и проверить, получится ли отправить изменения без повторного ввода пароля.

## 1. Проверка SSH и создание ключей

Сначала проверили версии SSH и Git.

~~~console
$ ssh -V
OpenSSH_10.5p1, LibreSSL 3.3.6
$ git --version
git version 2.50.1 (Apple Git-155)
~~~

Обе команды вывели версии программ, поэтому ничего устанавливать не пришлось.
Создали пару ключей Ed25519. При создании ключа дважды ввели парольную фразу.

~~~bash
ssh-keygen -t ed25519 -C github-ssh-lab -f ~/.ssh/id_ed25519
~~~

Получили два файла в папке `~/.ssh/`. Файл `id_ed25519` — приватный ключ, он остаётся на компьютере. Файл `id_ed25519.pub` — публичный ключ, его добавили на GitHub.

Проверили, что пустой пароль не подходит. Затем запустили ssh-agent и ввели пароль ключа ещё раз. Агент позволяет использовать ключ до конца сеанса без повторного ввода пароля.

~~~console
$ eval "$(ssh-agent -s)"
$ ssh-add ~/.ssh/id_ed25519
$ ssh-add -l
256 SHA256:FHZol7km0V6XxggZZZBeMWsOxwfyoiVC/v5OwQzu4qk github-ssh-lab (ED25519)
~~~

## 2. Добавление публичного ключа в GitHub

Скопировали публичный ключ в буфер обмена.

~~~bash
pbcopy < ~/.ssh/id_ed25519.pub
~~~

В GitHub открыли Settings → SSH and GPG keys → New SSH key. Выбрали Authentication Key, вставили содержимое файла и нажали Add SSH key.

Чтобы проверить, какой ключ принял GitHub, сравнили его отпечаток с отпечатком файла на Mac. Из подробного вывода SSH оставили название алгоритма и отпечаток принятого ключа.

~~~console
$ ssh-keygen -lf ~/.ssh/id_ed25519.pub
256 SHA256:FHZol7km0V6XxggZZZBeMWsOxwfyoiVC/v5OwQzu4qk github-ssh-lab (ED25519)
$ ssh -vT -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519.pub git@github.com
Server accepts key: ED25519 SHA256:FHZol7km0V6XxggZZZBeMWsOxwfyoiVC/v5OwQzu4qk
~~~

Значения SHA256 совпали.

## 3. Проверка подключения

~~~console
$ ssh -T git@github.com
Hi ikostryukov! You've successfully authenticated, but GitHub does not provide shell access.
~~~

В приветствии видим свой логин **ikostryukov**. Вход прошёл успешно. Последняя часть сообщения означает, что на GitHub нельзя открыть обычный терминал через SSH.

## 4. Клонирование и отправка изменений

Создали на GitHub пустой репозиторий и скопировали его на Mac. Для команд Git включили режим BatchMode, который запрещает SSH запрашивать пароль.

~~~console
$ git clone git@github.com:ikostryukov/github-ssh-lab.git
Cloning into 'github-ssh-lab'...
warning: You appear to have cloned an empty repository.
$ cd github-ssh-lab
$ git remote -v
origin	git@github.com:ikostryukov/github-ssh-lab.git (fetch)
origin	git@github.com:ikostryukov/github-ssh-lab.git (push)
~~~

Предупреждение о пустом репозитории появилось, потому что в нём ещё не было коммитов. В папке проекта создали файл README.md с описанием работы. Добавили его в Git и сохранили изменения в первом коммите.

~~~bash
git add README.md
git commit -m "Добавить отчёт о настройке SSH"
~~~
