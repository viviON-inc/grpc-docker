# grpc-docker
![example branch parameter](https://github.com/viviON-inc/grpc-docker/actions/workflows/php_server_connection_test.yml/badge.svg?branch=main)

## このリポジトリについて

gRPCをビルドしたDockerイメージを配布しています。

gRPCのPHP拡張モジュールにはビルド速度に課題があります。 (Issue. <https://github.com/grpc/grpc/issues/34278>)  
gRPCのビルド成果物のみ取得するアプローチで、  
コンテナのビルド速度を改善し、リリースのリードタイムを短縮することが本リポジトリの目的です。

※gRPC開発commumityによるイメージ管理リポジトリがあります。  
2024年10月時点で休止状態ですが、復活しましたらこちらの利用もご検討ください。  
<https://github.com/grpc/grpc-docker-library>

## 利用方法

下記を参考にCOPY, RUN命令を追記するようDockerfileを編集してください。

```Dockerfile
FROM php:8.4-fpm-bookworm

## ビルド処理を代替するためコメントアウトします。
# RUN pie install grpc/grpc-php-ext google/protobuf-ext

## grpc.so, protobuf.so を取得し、PHPの拡張モジュールディレクトリに配置します。
COPY --from=ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-protobuf5.37.0-bookworm /usr/local/lib/php/extensions/ /tmp/ext/
RUN mv /tmp/ext/grpc.so /tmp/ext/protobuf.so $(php-config --extension-dir)/ && docker-php-ext-enable grpc protobuf
```

protobuf.so が不要な場合は、grpc.so だけを取り出してください。

```Dockerfile
COPY --from=ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-protobuf5.37.0-bookworm /usr/local/lib/php/extensions/grpc.so /tmp/grpc.so
RUN mv /tmp/grpc.so $(php-config --extension-dir)/grpc.so && docker-php-ext-enable grpc
```

## 管理イメージ

### Target Platforms

- linux/amd64
- linux/arm64

### Repository

- `ghcr.io/vivion-inc/grpc-docker`

### Tags

#### PHP

grpc.so (<https://packagist.org/packages/grpc/grpc-php-ext>) と protobuf.so (<https://packagist.org/packages/google/protobuf-ext>) を含むイメージです。
拡張モジュールは [PIE (PHP Installer for Extensions)](https://github.com/php/pie) でビルドしています。
protobuf の PIE パッケージは PHP 8.2 以上が必要なため、PHP 8.2 以上のみ提供しています。

- Tag Format
  - `<PHP Version Prefix>-<gRPC Version Infix>-<protobuf Version Infix>-<libc Environment Suffix>`

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | --------------------------|
    | php8.2-pie           | grpc1.78.2           | protobuf5.37.0           | glibc2.31                 |
    | php8.3-pie           |                      |                          | glibc2.36                 |
    | php8.4-pie           |                      |                          | glibc2.41                 |
    | php8.5-pie           |                      |                          | bullseye                  |
    |                      |                      |                          | bookworm                  |
    |                      |                      |                          | trixie                    |

  - Example
    - `ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-protobuf5.37.0-bookworm`

#### 旧タグ (PECL)

`php<ver>-pecl-...` のタグは PECL でビルドしていた頃のイメージです。新たなビルドは行いませんが、引き続き取得できます。
PHP 7.3 / 7.4 / 8.0 / 8.1 は旧タグ (`php8.1-pecl-grpc1.78.0-bookworm` など) を利用してください。

##### gRPC

- Tag Format
  - `<PHP Version Prefix>-<gRPC Version Infix>-<libc Environment Suffix>`

    | PHP Version Prefixes | gRPC Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | --------------------------|
    | php7.3-pecl          | grpc1.78.0           | glibc2.31                 |
    | php7.4-pecl          |                      | bullseye                  |
    | php8.0-pecl          |                      |                           |

    | PHP Version Prefixes | gRPC Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | --------------------------|
    | php8.1-pecl          | grpc1.78.0           | glibc2.31                 |
    | php8.2-pecl          |                      | glibc2.36                 |
    | php8.3-pecl          |                      | glibc2.41                 |
    | php8.4-pecl          |                      | bullseye                  |
    | php8.5-pecl          |                      | bookworm                  |
    |                      |                      | trixie                    |

  - Example
    - `ghcr.io/vivion-inc/grpc-docker:php8.1-pecl-grpc1.78.0-bookworm`

##### gRPC + protobuf

- Tag Format
  - `<PHP Version Prefix>-<gRPC Version Infix>-<protobuf Version Infix>-<libc Environment Suffix>`
  - protobuf のバージョンは、PHP のバージョンごとに対応する最新の安定版です。

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | --------------------------|
    | php7.3-pecl          | grpc1.78.0           | protobuf3.24.4           | glibc2.31                 |
    | php7.4-pecl          |                      |                          | bullseye                  |

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | --------------------------|
    | php8.0-pecl          | grpc1.78.0           | protobuf3.25.9           | glibc2.31                 |
    |                      |                      |                          | bullseye                  |

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | --------------------------|
    | php8.1-pecl          | grpc1.78.0           | protobuf4.33.6           | glibc2.31                 |
    |                      |                      |                          | glibc2.36                 |
    |                      |                      |                          | bullseye                  |
    |                      |                      |                          | bookworm                  |

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | --------------------------|
    | php8.2-pecl          | grpc1.78.0           | protobuf5.37.0           | glibc2.31                 |
    | php8.3-pecl          |                      |                          | glibc2.36                 |
    | php8.4-pecl          |                      |                          | glibc2.41                 |
    | php8.5-pecl          |                      |                          | bullseye                  |
    |                      |                      |                          | bookworm                  |
    |                      |                      |                          | trixie                    |

  - Example
    - `ghcr.io/vivion-inc/grpc-docker:php8.1-pecl-grpc1.78.0-protobuf4.33.6-bookworm`
