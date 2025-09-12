# podman-exec-subprocess-reaper

## Usage

podman_exec [OPTIONS ...] CONTAINER COMMAND [ARGS...]

## Setup

Place the following two files in the same directory and grant them execute permissions.

次の2つのファイルを同じディレクトリに配置し、実行権限を与えてください。

podman_exec  
podman_exec_reaper

## Description

This is a wrapper script for `podman exec` command.
It ensures container subprocesses receive SIGTERM when the `podman exec` process is terminated.
(Standard podman exec does not propagate signals to container subprocesses as of v4.9.4.)

これは、`podman exec`コマンドのラッパースクリプトです。
`podman exec`プロセスが強制終了したときに、コンテナ内で起動したサブプロセスにも SIGTERM シグナルを送ります。
(Podmanは v4.9.4 現在、コンテナ内のサブプロセスにシグナルを中継しません。)

## Note

This script uses `pgrep` to identify and terminate subprocesses.
If multiple processes share the same command line, there is a risk
of unintentionally terminating one of them.
To avoid this, include a unique string in the command executed
via `podman exec`, such as by adding a dummy option.

強制終了するプロセスの選定に `pgrep` を使用しています。
そのため、コマンドラインが等しい複数のプロセスが存在すると、
意図せずそれらのプロセスを終了させてしまうリスクがあります。
これを避けるには、`podman exec` で起動するコマンドにダミーのオプションを
設定するなどして、コマンドラインが一意になるようにしてください。

## Release

2025-08-06 ver.1.0b m1e0jp  
2025-08-09 ver.1.1a  
2025-09-02 ver 2.0 サブプロセス回収用のサブプロセスを setsid で別のプロセスグループで実行  
