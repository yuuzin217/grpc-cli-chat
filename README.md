# grpc-cli-chat

[English](#english) | [日本語](#japanese)

---

<a id="english"></a>
## English

A simple CLI-based chat application built with Go and gRPC.

### Features
- **Auto-Matching:** Automatically pairs two users waiting in the matching pool into a chat room.
- **Real-time Chat:** Uses gRPC streams to provide real-time message broadcasting between matched users.
- **Docker Support:** Easy to build and run using Docker.

### Prerequisites
- Go 1.23+
- Protocol Buffers (if you want to re-generate the protobuf files)
- Docker (optional)

### Usage

#### Using Makefile and Docker
You can easily build and run the application using the provided `Makefile` and Docker:
```sh
# Build the Docker image
make build

# Run the Docker container
make run
```

#### Running Locally
To run the server and client locally without Docker:

1. Start the server in one terminal:
```sh
make run_server
```

2. Open another terminal and start the client:
```sh
make run_client
```

Enter your name, wait for another user to connect, and start chatting!

---

<a id="japanese"></a>
## 日本語

Go と gRPC を使用して作成された、シンプルな CLI ベースのチャットアプリケーションです。

### 機能
- **自動マッチング:** 待機中のユーザー2名を自動的にチャットルームにマッチングします。
- **リアルタイムチャット:** gRPC のストリームを使用して、マッチングしたユーザー間でリアルタイムにメッセージをやり取りします。
- **Docker サポート:** Docker を使って簡単にビルド・実行が可能です。

### 必要条件
- Go 1.23以上
- Protocol Buffers (protobuf ファイルを再生成する場合)
- Docker (任意)

### 使い方

#### Makefile と Docker を使用する場合
提供されている `Makefile` と Docker を使用して、簡単にビルドおよび実行できます：
```sh
# Docker イメージのビルド
make build

# Docker コンテナの実行
make run
```

#### ローカルで実行する場合
Docker を使用せずにローカルでサーバーとクライアントを実行するには：

1. 1つのターミナルでサーバーを起動します：
```sh
make run_server
```

2. 別のターミナルを開いてクライアントを起動します：
```sh
make run_client
```

名前を入力し、他のユーザーとマッチングされるのを待ってチャットを開始してください！
