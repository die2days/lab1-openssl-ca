# Лабораторна робота 1. Власний центр сертифікації на OpenSSL

Ієрархія PKI: кореневий центр (Root CA), проміжний центр (Intermediate CA), сертифікати сервера і клієнтів, CRL та OCSP. Середовище: GitHub Codespaces, OpenSSL 3.

## Структура

    root_ca/                      кореневий центр
      openssl.cnf                 конфігурація Root CA
      private/ca.key.pem          приватний ключ (AES-256, у git не зберігається)
      certs/ca.cert.pem           самопідписаний сертифікат
      intermediate/               проміжний центр
        openssl.cnf               конфігурація Intermediate CA
        private/                  ключі (у git не зберігаються)
        csr/                      запити на сертифікати
        certs/                    сертифікати, ланцюжок ca-chain, bundle
        crl/intermediate.crl.pem  список відкликаних сертифікатів
        index.txt                 база виданих сертифікатів (V дійсний, R відкликаний)
    results.txt                   результати перевірок

## Виконані кроки

1. **Структура Root CA.** Створено каталоги certs, crl, newcerts, private, файли index.txt, serial, crlnumber. Це база даних і лічильники центру сертифікації. Каталог private доступний лише власнику (chmod 700).
2. **Конфігурація openssl.cnf.** Описано шляхи, політику, строки та розширення (v3_ca, v3_intermediate_ca, crl_ext), за якими openssl ca видає сертифікати.
3. **Ключ Root CA.** Команда `openssl genrsa -aes256 -out private/ca.key.pem 4096` створює ключ RSA 4096 бітів, зашифрований паролем.
4. **Сертифікат Root CA.** Команда `openssl req -config openssl.cnf -key private/ca.key.pem -new -x509 -days 7300 -sha256 -extensions v3_ca -out certs/ca.cert.pem` створює самопідписаний сертифікат. Перевірка: поля Issuer і Subject збігаються, CA:TRUE.
5. **Проміжний центр.** Структура каталогів і конфігурація (профілі usr_cert, server_cert, ocsp). Ключ `intermediate.key.pem`, запит `openssl req ... -out csr/intermediate.csr.pem`.
6. **Підпис проміжного сертифіката.** `openssl ca -config openssl.cnf -extensions v3_intermediate_ca -days 3650 -notext -md sha256 -in intermediate/csr/intermediate.csr.pem -out intermediate/certs/intermediate.cert.pem`. Root CA підписує проміжний центр, pathlen:0 забороняє створювати нижчі центри.
7. **Ланцюжок.** `cat intermediate.cert.pem ca.cert.pem > ca-chain.cert.pem`, перевірка `openssl verify -CAfile ca-chain.cert.pem intermediate.cert.pem`. Ланцюжок потрібен, щоб перевіряючий міг дійти від сертифіката вузла до довіреного кореня.
8. **Сертифікати сервера та клієнтів.** Для localhost, client1 і client2 створено ключ, запит CSR і сертифікат, підписаний проміжним центром (`-extensions server_cert` та `usr_cert`). Створено bundle `localhost-bundle.cert.pem` (сертифікат сервера з ланцюжком). Усі сертифікати пройшли `openssl verify`.
9. **CRL.** Команда `openssl ca -gencrl` формує список відкликання, `openssl ca -revoke` відкликає client1, після чого CRL створюється повторно. Сервер `openssl s_server -Verify 2 -crl_check -CRL ...` відхилив client1 (`certificate revoked`) і прийняв client2. На боці клієнта `openssl verify -crl_check` показав revoked для client1 і OK для client2.
10. **OCSP.** Для відповідача створено окрему пару ключ/сертифікат з розширенням OCSP Signing. Відповідач запущено командою `openssl ocsp -port 2560 -index index.txt -CA ... -rkey ... -rsigner ...`. Запити `openssl ocsp -url http://127.0.0.1:2560 ...` показали статус good для localhost і client2 та revoked для client1.

## Результати

Виводи перевірок (verify, crl, crl_check, index.txt) наведено у `results.txt`. Скриншоти додаються до звіту.

## Безпека

Приватні ключі не зберігаються в репозиторії (.gitignore), їхні паролі не наводяться. Архів зі всіма файлами для здачі створюється окремо.
