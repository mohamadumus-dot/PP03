## Метрики кода М10 до

Дата замера: 07.12.2026 10:23

### Строки кода

| Язык | Файлов | Код | Комментарии | Пустые |
|---|---|---|---|---|
| C | 1023 | 1071224 | 157847 | 113631 |
| C/C++ header | 789 | 218279 | 36322 | 23566 |
| PHP | 203 | 17436 | 4572 | 3289 |
| XML | 96 | 6306 | 112 | 188 |
| C++ | 19 | 5549 | 624 | 1163 |
| JavaScript | 7 | 5412 | 562 | 962 |
| HTML | 11 | 351 | 0 | 33 |
| SQL | 3 | 144 | 4 | 18 |
| CSS | 1 | 133 | 6 | 18 |
| GDScript | 1 | 1 | 0 | 0 |
| **Итого** | 2153 | 1324835 | 200049 | 142868 |

### Сложность

| Метрика | Значение |
|---|---|
| Функций | 16944 |
| Средняя цикломатическая сложность | 7,92 |
| Максимальная сложность | 9952 — `scan` (php-src/ext/date/lib/parse_date.c:849) |
| Функций со сложностью > 10 | 2598 |
| Функций длиннее 50 строк | 1978 |

#### Самые сложные функции (сложность > 10)

| Функция | Где | Сложность | Строк |
|---|---|---|---|
| `scan` | php-src/ext/date/lib/parse_date.c:849 | 9952 | 23906 |
| `lex_scan` | php-src/Zend/zend_language_scanner.c:1103 | 1658 | 6205 |
| `match` | php-src/ext/pcre/pcrelib/pcre_exec.c:513 | 1533 | 4201 |
| `ini_lex` | php-src/Zend/zend_ini_scanner.c:364 | 1127 | 3411 |
| `gethex` | php-src/Zend/zend_strtod.c:1805 | 769 | 2015 |
| `compile_branch` | php-src/ext/pcre/pcrelib/pcre_compile.c:4453 | 766 | 2313 |
| `php_json_scan` | php-src/ext/json/json_scanner.c:105 | 536 | 1551 |
| `phpdbg_lex` | php-src/sapi/phpdbg/phpdbg_lexer.c:61 | 533 | 1950 |
| `zend_update_type_info` | php-src/ext/opcache/Optimizer/zend_inference.c:2271 | 448 | 1114 |
| `_php_curl_setopt` | php-src/ext/curl/interface.c:2118 | 354 | 600 |
| `php_http_parser_execute` | php-src/sapi/cli/php_http_parser.c:256 | 348 | 1030 |
| `match_at` | php-src/ext/mbstring/oniguruma/src/regexec.c:1292 | 318 | 1238 |
| `php_stream_url_wrap_http_ex` | php-src/ext/standard/http_fopen_wrapper.c:110 | 292 | 666 |
| `make_http_soap_request` | php-src/ext/soap/php_http.c:336 | 269 | 903 |
| `find_minlength` | php-src/ext/pcre/pcrelib/pcre_study.c:83 | 235 | 395 |

#### Самые длинные функции (> 50 строк)

| Функция | Где | Строк | Сложность |
|---|---|---|---|
| `scan` | php-src/ext/date/lib/parse_date.c:849 | 23906 | 9952 |
| `lex_scan` | php-src/Zend/zend_language_scanner.c:1103 | 6205 | 1658 |
| `match` | php-src/ext/pcre/pcrelib/pcre_exec.c:513 | 4201 | 1533 |
| `ini_lex` | php-src/Zend/zend_ini_scanner.c:364 | 3411 | 1127 |
| `compile_branch` | php-src/ext/pcre/pcrelib/pcre_compile.c:4453 | 2313 | 766 |
| `gethex` | php-src/Zend/zend_strtod.c:1805 | 2015 | 769 |
| `phpdbg_lex` | php-src/sapi/phpdbg/phpdbg_lexer.c:61 | 1950 | 533 |
| `php_json_scan` | php-src/ext/json/json_scanner.c:105 | 1551 | 536 |
| `unicode_lookup_property_name` | php-src/ext/mbstring/oniguruma/src/unicode_property_data.c:23042 | 1544 | 7 |
| `unicode_unfold_key` | php-src/ext/mbstring/oniguruma/src/unicode_unfold_key.c:74 | 1461 | 6 |
| `unicode_fold1_key` | php-src/ext/mbstring/oniguruma/src/unicode_fold1_key.c:70 | 1284 | 6 |
| `match_at` | php-src/ext/mbstring/oniguruma/src/regexec.c:1292 | 1238 | 318 |
| `zend_update_type_info` | php-src/ext/opcache/Optimizer/zend_inference.c:2271 | 1114 | 448 |
| `php_http_parser_execute` | php-src/sapi/cli/php_http_parser.c:256 | 1030 | 348 |
| `make_http_soap_request` | php-src/ext/soap/php_http.c:336 | 903 | 269 |

Перенесите итоговые числа в таблицу `practice/m03/metrics.md`.

