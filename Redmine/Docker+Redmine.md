# UbuntuにDocker+Redmineをインストールする


## Dockerをインストール

Ubuntuのターミナルで以下を順番に実行します。
```
sudo apt update
sudo apt install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Dockerのリポジトリを登録します。
```
echo "Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc" | \
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null
```

Dockerをインストールします。
```
sudo apt update

sudo apt install -y docker-ce docker-ce-cli \
containerd.io docker-buildx-plugin docker-compose-plugin
```

起動確認
```
sudo systemctl enable --now docker
sudo docker version
```


## Redmineの設定ファイルを作成

作業用ディレクトリを作ります。
```
mkdir -p ~/redmine
cd ~/redmine
```

設定ファイルを作成します。
```
nano compose.yaml
```

以下を貼り付けてください。
```
services:
  db:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_DB: redmine
      POSTGRES_USER: redmine
      POSTGRES_PASSWORD: ChangeThisPassword123
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U redmine -d redmine"]
      interval: 10s
      timeout: 5s
      retries: 5

  redmine:
    image: redmine:latest
    restart: always
    ports:
      - "3000:3000"
    environment:
      REDMINE_DB_POSTGRES: db
      REDMINE_DB_USERNAME: redmine
      REDMINE_DB_PASSWORD: ChangeThisPassword123
      REDMINE_DB_DATABASE: redmine
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - redmine_files:/usr/src/redmine/files

volumes:
  db_data:
  redmine_files:
```

※ ChangeThisPassword123 は必ず自分だけが知る強固なパスワードに変更してください。DBとRedmine側の値は一致させます。


## Redmineを起動

以下のコマンドを実行します。
```
sudo docker compose up -d
```

起動状態を確認します。
```
sudo docker compose ps
```

ログを確認する場合
```
sudo docker compose logs -f redmine
```

UbuntuのIPアドレスを確認します。
```
hostname -I
```

例えばIPアドレスが 192.168.1.100 なら、ブラウザで以下にアクセスします。
```
http://192.168.1.100:3000
```

初期ログイン情報
```
user = admin
password = admin
```


## よく使う管理コマンド
| 操作 | コマンド |
| :--- | :--- |	
| 起動 | `sudo docker compose up -d` |
| 停止 | `sudo docker compose stop` |
| 再起動 | `sudo docker compose restart` |
| ログ確認 | `sudo docker compose logs -f` |
| 状態確認 | `sudo docker compose ps` |
