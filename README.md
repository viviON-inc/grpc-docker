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
# RUN pie install grpc/grpc-php-ext

## grpc.soを取得し、PHPの拡張モジュールディレクトリに配置します。
COPY --from=ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-bookworm /usr/local/lib/php/extensions/grpc.so /tmp/grpc.so
RUN mv /tmp/grpc.so $(php-config --extension-dir)/grpc.so && docker-php-ext-enable grpc
```

protobuf 拡張モジュールも必要な場合は、grpc.so と protobuf.so の両方を含むイメージを利用してください。

```Dockerfile
FROM php:8.4-fpm-bookworm

## ビルド処理を代替するためコメントアウトします。
# RUN pie install grpc/grpc-php-ext google/protobuf-ext

## grpc.so, protobuf.so を取得し、PHPの拡張モジュールディレクトリに配置します。
COPY --from=ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-protobuf5.37.0-bookworm /usr/local/lib/php/extensions/ /tmp/ext/
RUN mv /tmp/ext/grpc.so /tmp/ext/protobuf.so $(php-config --extension-dir)/ && docker-php-ext-enable grpc protobuf
```

## 管理イメージ

### Target Platforms

- linux/amd64
- linux/arm64

### Repository

- `ghcr.io/vivion-inc/grpc-docker`

### Tags

拡張モジュールは [PIE (PHP Installer for Extensions)](https://github.com/php/pie) でビルドしています。

#### PHP

- Tag Format
  - `<PHP Version Prefix>-<gRPC Version Infix>-<libc Environment Suffix>`

    | PHP Version Prefixes | gRPC Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | --------------------------|
    | php8.0-pie           | grpc1.78.2           | glibc2.31                 |
    | php8.1-pie           |                      | glibc2.36                 |
    | php8.2-pie           |                      | glibc2.41                 |
    | php8.3-pie           |                      | bullseye                  |
    | php8.4-pie           |                      | bookworm                  |
    | php8.5-pie           |                      | trixie                    |

  - Example
    - `ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-bookworm`

#### PHP (gRPC + protobuf)

grpc.so に加えて protobuf.so (<https://packagist.org/packages/google/protobuf-ext>) を含むイメージです。
protobuf の PIE パッケージは PHP 8.2 以上が必要なため、PHP 8.2 以上のみ提供しています。

- Tag Format
  - `<PHP Version Prefix>-<gRPC Version Infix>-<protobuf Version Infix>-<libc Environment Suffix>`

    | PHP Version Prefixes | gRPC Version Infixes | protobuf Version Infixes | libc Environment Suffixes |
    | -------------------- | -------------------- | ------------------------ | ------------------------- |
    | php8.2-pie           | grpc1.78.2           | protobuf5.37.0           | glibc2.31, glibc2.36, bullseye, bookworm |
    | php8.3-pie           | grpc1.78.2           | protobuf5.37.0           | glibc2.31, glibc2.36, bullseye, bookworm |
    | php8.4-pie           | grpc1.78.2           | protobuf5.37.0           | glibc2.31, glibc2.36, glibc2.41, bullseye, bookworm, trixie |
    | php8.5-pie           | grpc1.78.2           | protobuf5.37.0           | glibc2.36, glibc2.41, bookworm, trixie |

  - Example
    - `ghcr.io/vivion-inc/grpc-docker:php8.4-pie-grpc1.78.2-protobuf5.37.0-bookworm`

#### 旧タグ (PECL)

`php<ver>-pecl-...` のタグは PECL でビルドしていた頃のイメージです。新たなビルドは行いませんが、引き続き取得できます。
PHP 7.3 / 7.4 は PIE に対応していないため、旧タグ (`php7.3-pecl-grpc1.78.0-bullseye` など) を利用してください。
