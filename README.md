# Курсовая работа МИФИ-2026

Развёрнут РЕД ОС 8 (без GUI), настроены безопасность и веб-сервер nginx.
Уникальный номер студента: 265225.

## Пункт → Как выполнено

| Раздел | Что сделано | Как проверено |
|---|---|---|
| 1.1 Сеть | DHCP на интерфейсе eth0 | ip addr |
| 1.2 Hostname | mephi-2026.domain.local | hostnamectl |
| 1.3 Ping | ping до 8.8.8.8 | ping.out |
| 2.1–2.3 Пакеты | dnf update; dnf install nginx libcap-ng-utils; dnf download tcpdump + rpm -i | dnf.out |
| 3.1 ФС | раздел на /dev/sdb, ext4, метка MEPHI_WEB | lsblk -f |
| 3.2 Монтирование | /mephi-web, fstab по метке | fstab, stat.out |
| 4.1 nginx | systemctl enable --now nginx | journalctl.out |
| 4.2 Журнал | journalctl -u nginx -b | journalctl.out |
| 5.1 DAC | users 5501–5503, group curators 4444, ACL | stat.out, getfacl |
| 5.2 Capabilities | setcap cap_net_admin,cap_net_raw+eip /usr/sbin/tcpdump, снят setuid | getcap.out |
| 5.3 SELinux | Enforcing, контекст для /mephi-web | getenforce.out, stat.out |
| 6.1 Локальный вход | кураторам запрещён вход через PAM | проверка логина curator1 |
| 6.2 Пароли | chage -M 90; minlen = 12 | shadow, pwquality.conf |
| 7.1–7.2 Страница | /mephi-web/index.html | curl.out, скриншот |
