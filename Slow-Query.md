```ini
[mysqld]
slow_query_log = true
slow_query_log_file = /var/log/mysql-slow.sql
long_query_time = 5
```

```
/usr/sbin/mysqld, Version: 8.0.33 (MySQL Community Server - GPL). started with:
Tcp port: 3306  Unix socket: /var/run/mysqld/mysqld.sock
Time                 Id Command    Argument
# Time: 2023-06-17T02:38:33.379062Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    36
# Query_time: 7.015126  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
use app;
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:34.928632Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    47
# Query_time: 8.375746  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:35.051452Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    23
# Query_time: 8.791572  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:35.053290Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    57
# Query_time: 8.831687  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:35.682055Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    68
# Query_time: 9.466145  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:35.685031Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    55
# Query_time: 9.399012  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:35.994679Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    18
# Query_time: 9.436308  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.018270Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    59
# Query_time: 9.753657  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.071690Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    45
# Query_time: 7.792819  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.384037Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    14
# Query_time: 10.105424  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.384750Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    81
# Query_time: 7.675852  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.499030Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   110
# Query_time: 10.222644  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.685113Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    35
# Query_time: 10.463961  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.685476Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    76
# Query_time: 10.409906  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.688032Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    44
# Query_time: 9.491145  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969507;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.956937Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    66
# Query_time: 10.681202  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:36.980434Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    64
# Query_time: 10.769300  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.201174Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    32
# Query_time: 10.925168  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.413399Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    12
# Query_time: 9.490795  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969507;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.444606Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    85
# Query_time: 10.954984  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.560567Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    33
# Query_time: 11.276141  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.581805Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   109
# Query_time: 11.307981  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.587666Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    96
# Query_time: 11.327929  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.647962Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    51
# Query_time: 11.475554  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.703902Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    24
# Query_time: 11.420473  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.841869Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    29
# Query_time: 11.420315  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.883265Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    78
# Query_time: 11.601259  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.901431Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    99
# Query_time: 9.622843  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:37.974070Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    37
# Query_time: 11.714308  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.061844Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    61
# Query_time: 11.462697  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.062966Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    39
# Query_time: 11.800008  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.117357Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    25
# Query_time: 9.442369  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.158057Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    56
# Query_time: 11.985073  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.200955Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    84
# Query_time: 11.982607  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.217509Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    41
# Query_time: 9.545880  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.255639Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    34
# Query_time: 12.033806  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.261735Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    20
# Query_time: 11.822309  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.282622Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    15
# Query_time: 11.996878  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.414105Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    62
# Query_time: 12.140838  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969506;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.549127Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    72
# Query_time: 9.850250  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.785636Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    90
# Query_time: 10.175642  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:38.894342Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    83
# Query_time: 10.607180  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.088434Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    46
# Query_time: 8.808552  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.207712Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   103
# Query_time: 11.183472  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.442042Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    49
# Query_time: 11.158775  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.520897Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   101
# Query_time: 10.359005  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969509;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.521839Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    60
# Query_time: 11.239286  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.579246Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    87
# Query_time: 11.413075  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.620437Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    79
# Query_time: 11.631211  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969507;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.718219Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    31
# Query_time: 10.905205  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.993239Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   104
# Query_time: 11.572602  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:39.996004Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    97
# Query_time: 11.422209  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.026966Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    58
# Query_time: 11.342087  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.115589Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    98
# Query_time: 11.829932  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.221587Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    21
# Query_time: 11.910477  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.600741Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    38
# Query_time: 10.509835  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.797032Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    65
# Query_time: 10.808131  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969509;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:40.995382Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    42
# Query_time: 10.969485  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.069589Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    70
# Query_time: 12.003699  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969509;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.210672Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    80
# Query_time: 10.885008  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.315059Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    89
# Query_time: 12.989086  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969508;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.336048Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    48
# Query_time: 12.101165  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969509;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.342069Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    54
# Query_time: 11.300746  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.851588Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    30
# Query_time: 11.698711  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:41.925393Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    19
# Query_time: 12.868443  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969509;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:42.299153Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    86
# Query_time: 12.172273  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:42.368219Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    40
# Query_time: 12.076479  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969510;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:43.189062Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    53
# Query_time: 5.531993  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:44.841140Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    47
# Query_time: 9.909393  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969514;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:44.993428Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    41
# Query_time: 6.746395  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:45.423567Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    36
# Query_time: 8.788636  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:45.580538Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    12
# Query_time: 8.165887  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:45.717038Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    88
# Query_time: 8.940015  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:46.117177Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    59
# Query_time: 9.786145  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:46.152579Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   108
# Query_time: 8.751550  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:46.203078Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    33
# Query_time: 8.559050  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:46.795958Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   110
# Query_time: 10.206043  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:46.923329Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    26
# Query_time: 8.240298  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.041380Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    14
# Query_time: 10.657293  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.181763Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    32
# Query_time: 9.947738  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.267730Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    57
# Query_time: 8.400968  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.280076Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    34
# Query_time: 8.974045  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.377514Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    74
# Query_time: 9.744658  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.467810Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    39
# Query_time: 9.226785  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.528608Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    56
# Query_time: 9.242074  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.650048Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    75
# Query_time: 11.327839  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.707661Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    44
# Query_time: 11.019594  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:47.941765Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    90
# Query_time: 9.103015  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.050666Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    69
# Query_time: 11.516574  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.251217Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    51
# Query_time: 10.577173  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.277111Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    55
# Query_time: 9.607826  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.328266Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    16
# Query_time: 11.684252  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969516;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.390800Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    43
# Query_time: 9.098605  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969519;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.394712Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    23
# Query_time: 9.626997  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.506945Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    27
# Query_time: 11.258927  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.579499Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    85
# Query_time: 10.997632  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.624493Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    20
# Query_time: 10.315478  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:48.885321Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    95
# Query_time: 9.693144  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969519;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.017839Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    66
# Query_time: 11.306868  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969517;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.155299Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   107
# Query_time: 10.902057  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.219594Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    17
# Query_time: 10.767345  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.243391Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    72
# Query_time: 10.686609  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.305899Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:   101
# Query_time: 9.648583  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969519;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.560492Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    50
# Query_time: 10.892297  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.627702Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    13
# Query_time: 10.960928  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.656463Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    83
# Query_time: 10.711430  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.760557Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    82
# Query_time: 10.904520  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.875204Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    93
# Query_time: 11.338894  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.974852Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    84
# Query_time: 11.639257  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:49.983615Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    46
# Query_time: 10.778538  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969519;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:50.119565Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    15
# Query_time: 11.784543  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:50.167395Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    62
# Query_time: 11.737011  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:50.557032Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    18
# Query_time: 12.102803  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686969518;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T02:38:52.129027Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    24
# Query_time: 5.320921  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969526;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T02:38:53.624377Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    25
# Query_time: 5.366360  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969528;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T02:38:53.732224Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    43
# Query_time: 5.132139  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969528;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T02:38:53.830569Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    71
# Query_time: 5.195941  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969528;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T02:39:03.364963Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    53
# Query_time: 5.011470  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969538;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T02:39:17.147347Z
# User@Host: mysql[mysql] @  [172.18.0.3]  Id:    19
# Query_time: 5.179843  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686969551;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
```