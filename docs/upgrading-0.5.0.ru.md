# Переход nova-http с 0.4.1 на 0.5.0

[English version](upgrading-0.5.0.md)

В HTTP 0.5 используются атрибуты стабильности D524, например
`#stable(since: "0.1")`. До выпуска Oracle используйте ревизию из pkg-gate.yml. После выпуска собирайте пакет с Oracle из `refs/tags/oracle-v0.1.20` и используйте
стандартную библиотеку, рантайм C и подмодуль libuv из той же копии. Для сборки
Oracle из исходников используйте Rust 1.85 и выполните
`cargo build --release --locked --bin nova` в `nova-cli`. Для проверки пакета
на Linux также нужны clang, CMake, Make, системный инструментарий C и файлы
разработки Boehm GC.

HTTP 0.5.0 требует TLS 0.5.x и Compress 0.4.x. В потребителях обновите диапазон HTTP и диапазоны прямых
зависимостей TLS и Compress, если они объявлены. Выполните `nova update` и
сверьте версии и коммиты в `nova.lock.toml` с тегами. Добавьте сгенерированный
lock-файл в коммит. Проверяйте опубликованный граф в чистой копии без
`nova.override.toml`.

Для проверки пакета HTTP соберите `src/worker/main.nv` из точного коммита
Compress в lock-файле. Перед `nova test src --full` укажите путь к полученному
исполняемому файлу в `COMPRESS_WORKER_EXE`. Укажите пути к соответствующей копии
Oracle в `NOVA_STD_PATH`, `NOVA_RT_DIR` и `NOVA_CG_INCLUDE`.
