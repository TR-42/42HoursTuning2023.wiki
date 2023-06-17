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
# Time: 2023-06-17T00:14:41.567826Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    16
# Query_time: 14.956258  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
use app;
SET timestamp=1686960866;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.568230Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 12.178959  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960869;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.567826Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 6.237355  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960875;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.569270Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    54
# Query_time: 9.201647  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960872;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.569927Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 15.921734  Lock_time: 0.000006 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960865;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.570538Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 12.181416  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960869;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.580164Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 13.960333  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960867;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:41.581311Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    24
# Query_time: 12.663392  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960868;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:14:48.516909Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 22.411763  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960866;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517110Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    19
# Query_time: 20.911915  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960867;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517246Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    45
# Query_time: 16.145014  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960872;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517271Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 22.941531  Lock_time: 0.000007 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960865;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517407Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    76
# Query_time: 13.202177  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960875;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.516915Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    88
# Query_time: 13.196632  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960875;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517442Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 20.916347  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960867;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517933Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    30
# Query_time: 19.599596  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960868;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:14:48.517112Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 17.515567  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960871;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:42.206865Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 5.475430  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960936;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:43.136384Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 6.894448  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960936;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:43.208217Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    34
# Query_time: 5.080961  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960938;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:15:43.330239Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   104
# Query_time: 7.081961  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960936;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:43.407550Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 5.296512  Lock_time: 0.000005 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960938;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:45.677073Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   100
# Query_time: 7.535599  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:45.820367Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    58
# Query_time: 7.676185  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:45.835360Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 7.689208  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:46.005758Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    36
# Query_time: 7.857256  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:46.109300Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    11
# Query_time: 7.940005  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:46.171070Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   103
# Query_time: 8.023855  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:46.317436Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    74
# Query_time: 8.168219  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:47.140388Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    80
# Query_time: 8.994236  Lock_time: 0.000006 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960938;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:49.003300Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    57
# Query_time: 5.053566  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960943;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:49.012982Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 5.028653  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960943;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:15:49.279811Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 5.290169  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960943;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:49.452862Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 5.455725  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960943;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:49.494168Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 5.508305  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960943;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:15:49.692121Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 5.707704  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960943;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:15:50.159549Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    25
# Query_time: 6.163138  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960943;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:50.160907Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 6.173195  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960943;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:50.272022Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 6.304212  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960943;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:15:50.272022Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 6.284465  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960943;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:08.792641Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    90
# Query_time: 5.318489  Lock_time: 0.000001 Rows_sent: 20  Rows_examined: 300021
SET timestamp=1686960963;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY entry_date ASC, kana ASC LIMIT 20 OFFSET 0;
# Time: 2023-06-17T00:16:09.510792Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 10.818554  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:10.731313Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    54
# Query_time: 5.042894  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960965;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:16:10.841922Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 5.134633  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960965;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:16:11.213735Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    16
# Query_time: 5.328237  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960965;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:11.961782Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 6.255299  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960965;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:12.008299Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 6.277739  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960965;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:12.279318Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 13.604050  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:12.622332Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    29
# Query_time: 6.933236  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960965;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:16:13.046345Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 6.761867  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960966;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:13.190540Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 6.626730  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960966;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:13.260681Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 6.469349  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960966;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:13.971322Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 15.277117  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:14.304226Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    76
# Query_time: 8.461118  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960965;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:14.539501Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    87
# Query_time: 13.658577  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960960;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:14.755261Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 13.867445  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960960;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '176031c5-fc20-4c3e-88f6-5992e30e4289' AND belong = true);
# Time: 2023-06-17T00:16:14.920667Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    68
# Query_time: 16.219868  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:15.005783Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 14.123901  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960960;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:15.505490Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    88
# Query_time: 16.810981  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:16.042383Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 15.161536  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960960;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:17.367249Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 7.958356  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960969;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:17.501060Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 8.166850  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960969;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:17.690185Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 5.410462  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960972;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:18.248727Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    98
# Query_time: 19.554893  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:18.453390Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 5.262769  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960973;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:18.478270Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 5.426736  Lock_time: 0.000003 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960973;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:18.491479Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 5.230459  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960973;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:18.521489Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    82
# Query_time: 9.157619  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686960969;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:20.046692Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 6.075002  Lock_time: 0.000003 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960973;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:20.369018Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    68
# Query_time: 5.322779  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960975;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:20.371396Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 5.959613  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960974;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:20.456228Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    29
# Query_time: 7.833206  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960972;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:20.674413Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    76
# Query_time: 6.370116  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960974;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:20.679368Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 5.921969  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960974;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:21.622694Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 6.616474  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960975;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:22.430090Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    24
# Query_time: 23.726466  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:27.508201Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    91
# Query_time: 28.804719  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960958;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:29.240962Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    57
# Query_time: 27.036861  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960962;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:29.686235Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    36
# Query_time: 27.477222  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960962;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '9d0d6c45-4632-4009-8b74-bcc4c6493692' AND belong = true);
# Time: 2023-06-17T00:16:31.369758Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    30
# Query_time: 29.605806  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960961;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:31.761645Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    28
# Query_time: 28.272909  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'b2d49986-6025-4687-adb2-3208b99f51fa' AND belong = true);
# Time: 2023-06-17T00:16:31.910764Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   104
# Query_time: 28.415281  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960963;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:33.336490Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    42
# Query_time: 29.871213  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960963;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:34.888903Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 31.390408  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'd422e16c-d00d-4f59-8252-e07e72ea2f72' AND belong = true);
# Time: 2023-06-17T00:16:35.005148Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    81
# Query_time: 32.796169  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960962;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:35.096255Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    60
# Query_time: 31.608740  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '26782433-28b0-406f-99ea-bca94c5f8798' AND belong = true);
# Time: 2023-06-17T00:16:36.281353Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    74
# Query_time: 32.779143  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '05bee389-6d67-4a41-92be-96d4fddc357b' AND belong = true);
# Time: 2023-06-17T00:16:36.283899Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    39
# Query_time: 32.791406  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '4cdb280f-63da-4eff-ac51-8d19ccac9583' AND belong = true);
# Time: 2023-06-17T00:16:36.293306Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    17
# Query_time: 32.803940  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960963;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '88cb2e5e-512d-43af-b9f1-2e9c1caa8b03' AND belong = true);
# Time: 2023-06-17T00:16:36.493271Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 33.028730  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960963;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:36.771048Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 31.074544  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960965;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:36.930160Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    48
# Query_time: 33.465805  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960963;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:37.261673Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    53
# Query_time: 31.558217  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960965;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:37.397606Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    67
# Query_time: 31.694797  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960965;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:37.751698Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    44
# Query_time: 28.991034  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:37.787502Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 27.216610  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960970;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:37.919757Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 32.207266  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960965;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:38.404087Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   100
# Query_time: 30.130642  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:38.884649Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    75
# Query_time: 33.172725  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960965;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'cf010bee-051c-467a-a7b2-0f73445731fc' AND belong = true);
# Time: 2023-06-17T00:16:39.121990Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 29.233158  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960969;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:39.217669Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   109
# Query_time: 29.403427  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960969;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:39.309163Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    90
# Query_time: 30.507608  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:40.339439Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    40
# Query_time: 32.070467  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:40.375854Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    45
# Query_time: 34.661864  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960965;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:40.533986Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    80
# Query_time: 28.577782  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960971;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:40.572185Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 5.681338  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960994;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:40.658212Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 28.696182  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960971;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:40.842661Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    61
# Query_time: 35.128991  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960965;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:40.894160Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    19
# Query_time: 40.461610  Lock_time: 0.000003 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960960;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:42.046277Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 33.241373  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:42.564925Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 5.321681  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960997;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:42.611488Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    89
# Query_time: 36.909241  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960965;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:42.615325Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 31.772635  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960970;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:43.171560Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    93
# Query_time: 32.521988  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960970;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:43.200462Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 33.042753  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960970;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:43.477710Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    28
# Query_time: 6.235225  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960997;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:43.996123Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   102
# Query_time: 38.280145  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960965;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:44.081216Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    53
# Query_time: 6.819221  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960997;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:45.083965Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    92
# Query_time: 36.365238  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960968;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:45.695422Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    10
# Query_time: 35.988390  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960969;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:45.988562Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    48
# Query_time: 8.745877  Lock_time: 0.000004 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686960997;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:46.474645Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   106
# Query_time: 36.721905  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960969;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:47.411504Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    54
# Query_time: 36.680145  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960970;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:48.778518Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 6.158088  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961002;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:48.778717Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 6.212115  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961002;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:48.948366Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 31.443349  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960977;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:49.049663Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 31.682328  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960977;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:49.191612Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 7.140272  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961002;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:49.537569Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    93
# Query_time: 6.364685  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961003;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:49.631849Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 33.954937  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960975;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:49.861285Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    16
# Query_time: 38.647500  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960971;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:50.353535Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 33.993455  Lock_time: 0.000005 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960976;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:50.438513Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   108
# Query_time: 40.660820  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960969;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:16:51.289135Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    95
# Query_time: 45.589513  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.502694Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 33.812417  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960977;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:51.532938Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    59
# Query_time: 45.831391  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.598401Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    70
# Query_time: 43.083868  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.611346Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    86
# Query_time: 45.914569  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.614042Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    23
# Query_time: 45.908598  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.661068Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    48
# Query_time: 5.669536  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961005;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:51.849058Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 46.149126  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:51.969454Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    51
# Query_time: 46.267228  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:52.029405Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 43.479275  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:52.220235Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    88
# Query_time: 36.445196  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960975;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:52.454206Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 45.311394  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960967;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.074111Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    11
# Query_time: 43.850589  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960969;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.402489Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   103
# Query_time: 51.196715  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960962;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.402983Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 47.695186  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.419350Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 34.857157  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960978;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '1bc26918-5381-42a9-9349-16da02d60f21' AND belong = true);
# Time: 2023-06-17T00:16:53.727286Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 45.779763  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960967;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.867832Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 45.232878  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.966315Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    49
# Query_time: 48.254794  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:53.996807Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 48.278626  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:54.444248Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 48.749196  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:54.822357Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    37
# Query_time: 52.601638  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960962;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:55.310286Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 6.438019  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961008;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:55.451404Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    13
# Query_time: 49.751758  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:55.561424Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 6.505753  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961009;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T00:16:56.114060Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    83
# Query_time: 50.417228  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:56.184091Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    82
# Query_time: 37.498672  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686960978;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:16:56.229984Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    56
# Query_time: 50.545474  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:56.238930Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    78
# Query_time: 50.522167  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:56.818585Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    59
# Query_time: 5.011494  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961011;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:57.367509Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 51.656938  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:57.471943Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    96
# Query_time: 51.763005  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:57.489537Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 5.455514  Lock_time: 0.000006 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961012;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:57.805398Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 5.351125  Lock_time: 0.000005 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961012;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:58.220874Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    51
# Query_time: 6.251155  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961011;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:58.415354Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 6.378332  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961012;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:58.462902Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   101
# Query_time: 52.756884  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:58.786085Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    58
# Query_time: 56.580413  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960962;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:58.790840Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    11
# Query_time: 5.716302  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961013;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:59.318488Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 5.449294  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961013;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:59.532462Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 5.803159  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961013;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:16:59.585773Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    22
# Query_time: 51.389020  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:16:59.924664Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 5.479994  Lock_time: 0.000005 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961014;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:00.859112Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    49
# Query_time: 6.892140  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961013;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:00.880249Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    50
# Query_time: 52.525615  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:01.324701Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 7.236688  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:01.534147Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 8.103699  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961013;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:01.563595Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    78
# Query_time: 5.324471  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961016;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:01.628243Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    52
# Query_time: 55.932741  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:01.629555Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    34
# Query_time: 53.063586  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:03.585388Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    41
# Query_time: 55.441362  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:03.846207Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 6.478639  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961017;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:03.877507Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    96
# Query_time: 6.404882  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961017;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:04.061266Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 6.252542  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961017;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:04.374916Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    21
# Query_time: 58.662801  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:04.386410Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 58.689233  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:05.587398Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 57.461468  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:05.902500Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 6.576771  Lock_time: 0.000005 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961019;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:05.990015Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    25
# Query_time: 60.279184  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960965;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:06.186469Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   101
# Query_time: 7.721720  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961018;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:06.235619Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    31
# Query_time: 57.280041  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960968;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:06.914804Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    78
# Query_time: 5.350843  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961021;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:06.999040Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 46.951056  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:07.463575Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    50
# Query_time: 6.572714  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961020;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:08.515360Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    68
# Query_time: 48.145818  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:09.282425Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   109
# Query_time: 30.063449  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960999;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:10.615671Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   100
# Query_time: 32.076618  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960998;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:10.876630Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    89
# Query_time: 28.257542  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961002;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:10.878986Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 30.086012  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961000;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:11.294246Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 52.815642  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960978;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:11.453655Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    44
# Query_time: 33.625830  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960997;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:11.761070Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    21
# Query_time: 7.377697  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961024;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:11.851056Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    29
# Query_time: 51.389090  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:12.019594Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 30.818332  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961001;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:12.148362Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 31.489031  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961000;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:12.406024Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    80
# Query_time: 31.856604  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961000;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:12.446772Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 7.022084  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961025;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:12.562091Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    61
# Query_time: 31.714430  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961000;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:12.655644Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    98
# Query_time: 54.405849  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960978;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:12.656324Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    24
# Query_time: 50.225415  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960982;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:12.760080Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    17
# Query_time: 36.463368  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960996;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:12.763107Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    40
# Query_time: 32.423607  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961000;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:13.521130Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 55.066956  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960978;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:13.884325Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    92
# Query_time: 28.798518  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961005;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:14.458878Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    10
# Query_time: 28.762774  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961005;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:14.782181Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 31.579304  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961003;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:14.846991Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 54.469088  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:14.862385Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 54.181668  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:15.349408Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    87
# Query_time: 55.847944  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960979;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:17.156230Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    93
# Query_time: 27.618013  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961009;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:17.888020Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    75
# Query_time: 39.002770  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960998;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:17.943746Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   106
# Query_time: 31.468652  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961006;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:17.950345Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 28.638334  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961009;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:18.081540Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    90
# Query_time: 38.771903  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686960999;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:18.294626Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    40
# Query_time: 5.528365  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961032;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:18.394785Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 5.581748  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961032;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:18.699454Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    89
# Query_time: 7.822206  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961030;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:18.894449Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    28
# Query_time: 35.412396  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961003;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:18.902394Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   108
# Query_time: 28.462104  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961010;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:19.103634Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    61
# Query_time: 6.523163  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961032;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:19.371411Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 7.222635  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961032;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:19.959446Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    10
# Query_time: 5.500259  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961034;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:19.961938Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 5.174030  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961034;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:19.975385Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 31.195764  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961008;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:20.180670Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   102
# Query_time: 36.183001  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961003;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:20.533407Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    76
# Query_time: 59.858327  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960980;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:20.990612Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    86
# Query_time: 29.379216  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961011;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:21.417288Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    36
# Query_time: 51.730610  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960989;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:21.503232Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    53
# Query_time: 37.421970  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961004;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:21.642414Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    54
# Query_time: 34.188958  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961007;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:21.983673Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    48
# Query_time: 30.185579  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961011;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:22.498282Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    57
# Query_time: 53.254076  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960989;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:22.799464Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 33.164637  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961009;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:23.253997Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    91
# Query_time: 55.745729  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960987;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:24.313225Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   108
# Query_time: 5.409271  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961038;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:24.316389Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 62.568972  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960981;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:24.393437Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    16
# Query_time: 34.526467  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961009;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:25.239523Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    30
# Query_time: 53.868898  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960991;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:25.279453Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    23
# Query_time: 33.482524  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961011;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:26.119856Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    95
# Query_time: 34.698842  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961011;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:26.504142Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 30.908341  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961015;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:27.098104Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 36.737340  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961010;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:27.527150Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 32.189746  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961015;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:27.534905Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    74
# Query_time: 51.251242  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960996;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:27.880066Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   104
# Query_time: 52.143708  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960995;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:27.997736Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 50.161483  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960997;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:28.272225Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    13
# Query_time: 32.815596  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961015;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:28.318219Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 50.398395  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960997;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:28.442627Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 34.752819  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:29.080036Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    39
# Query_time: 52.795788  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960996;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:29.571239Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    88
# Query_time: 33.760769  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961015;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:29.805889Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 31.387861  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961018;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:30.308245Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    34
# Query_time: 28.209069  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961022;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:30.452802Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 32.962921  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961017;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:30.496316Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    37
# Query_time: 35.673190  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:30.705107Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    60
# Query_time: 55.606965  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960995;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:30.844760Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    83
# Query_time: 34.717334  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:30.922441Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    96
# Query_time: 24.781654  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:31.105888Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    59
# Query_time: 34.287174  Lock_time: 0.000004 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961016;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:31.419626Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    70
# Query_time: 39.811589  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961011;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:31.938399Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    11
# Query_time: 33.147269  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961018;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:31.967923Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    67
# Query_time: 54.568469  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960997;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:32.055028Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    51
# Query_time: 33.833219  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961018;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:32.141731Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 32.216783  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961019;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:32.164002Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    22
# Query_time: 32.577835  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961019;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:32.252126Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 35.403411  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961016;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:32.865960Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    56
# Query_time: 36.634875  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961016;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:33.870938Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    41
# Query_time: 30.283234  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961023;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:34.163609Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 6.636342  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961047;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:34.677594Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 29.027575  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:34.818706Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 33.284069  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961021;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:35.484585Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 35.951803  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961019;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:35.640707Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 7.322422  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686961048;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T00:17:35.706440Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 34.381468  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961021;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:36.598253Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 57.472376  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960999;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:37.124384Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    52
# Query_time: 35.493049  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961021;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:37.444819Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 31.541987  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:37.457177Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 5.078974  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961052;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:37.528086Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   103
# Query_time: 34.894725  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961022;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:37.552794Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    50
# Query_time: 30.089159  Lock_time: 0.000005 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961027;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:37.983703Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 34.137199  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961023;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '0e1c7100-9655-434e-8ce6-df79b0e39905' AND belong = true);
# Time: 2023-06-17T00:17:37.987893Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    31
# Query_time: 31.751926  Lock_time: 0.000005 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:38.013362Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 32.360325  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:38.126387Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    81
# Query_time: 59.354216  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960998;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:38.463632Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    49
# Query_time: 37.596595  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961020;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:39.266157Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 6.354201  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961052;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:39.319387Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    19
# Query_time: 58.416166  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961000;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:39.320918Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    45
# Query_time: 58.923069  Lock_time: 0.000003 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961000;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:39.643204Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    58
# Query_time: 34.449975  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961025;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:40.285652Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    78
# Query_time: 33.370557  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:40.404027Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    25
# Query_time: 34.363576  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961026;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:40.675007Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 33.675916  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:40.681039Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   101
# Query_time: 34.494513  Lock_time: 0.000005 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:40.861187Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 6.035610  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961054;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:40.866535Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    56
# Query_time: 7.998023  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961052;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:41.624854Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    42
# Query_time: 63.307729  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686960998;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:41.631358Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 6.942681  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961054;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:41.729385Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   100
# Query_time: 31.113314  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961030;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:41.814877Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    68
# Query_time: 33.299089  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961028;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'e35a63bf-a5ea-4c92-a03c-d9814f78870f' AND belong = true);
# Time: 2023-06-17T00:17:41.861077Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    41
# Query_time: 6.621591  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961055;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:42.184048Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    17
# Query_time: 29.417782  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961032;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:42.338719Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    82
# Query_time: 35.577161  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961026;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:42.441781Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 6.956362  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961055;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:42.448458Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 7.373847  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961055;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:42.658452Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 6.947665  Lock_time: 0.000004 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961055;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:42.844059Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 31.964770  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961030;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:43.885848Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   109
# Query_time: 34.603350  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961029;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:43.937799Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 8.297035  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961055;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:44.067247Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 6.374909  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961057;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:44.523887Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    44
# Query_time: 33.069455  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961031;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:44.605745Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    22
# Query_time: 7.498828  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961057;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:44.680344Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 33.373048  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961031;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:44.711127Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 8.007357  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961056;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:44.747984Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 32.720104  Lock_time: 0.000006 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961032;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:45.586970Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 7.588639  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961057;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:17:45.828780Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 32.307195  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961033;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:46.172663Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 56.849471  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961009;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:17:46.449735Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    21
# Query_time: 34.687892  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961031;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:47.220002Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 27.848133  Lock_time: 0.000010 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961039;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:47.477499Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    80
# Query_time: 35.064774  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961032;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:47.521543Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    75
# Query_time: 29.627208  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961037;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:47.613126Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    98
# Query_time: 34.699049  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961032;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:47.801167Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    28
# Query_time: 28.874172  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961038;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:48.002748Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    89
# Query_time: 29.082146  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961038;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:48.077256Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 33.145607  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961034;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:48.188274Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    29
# Query_time: 36.337160  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961031;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:17:48.254916Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    87
# Query_time: 32.898518  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961035;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:48.642548Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    40
# Query_time: 30.347848  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961038;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:48.914191Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 33.868858  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961035;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:49.179844Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    92
# Query_time: 35.295154  Lock_time: 0.000006 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961033;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:49.235376Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    24
# Query_time: 32.381853  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961036;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:50.268207Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 31.873021  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961038;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:52.181681Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    93
# Query_time: 35.018057  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961037;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:52.831117Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 32.868796  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961039;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:53.393154Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    61
# Query_time: 34.285823  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961039;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:53.715367Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 35.764422  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961037;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:54.451174Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    10
# Query_time: 34.491665  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961039;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:55.010117Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    90
# Query_time: 36.928254  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961038;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:56.167278Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   106
# Query_time: 38.223155  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961037;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:57.407406Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    30
# Query_time: 32.166811  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961045;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:58.350622Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    16
# Query_time: 33.949921  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961044;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:17:58.899593Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    23
# Query_time: 33.410479  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961045;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:01.369747Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    95
# Query_time: 35.246856  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961046;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:01.570983Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   104
# Query_time: 33.690628  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961047;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:01.581607Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 35.032415  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961046;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:01.800929Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    74
# Query_time: 34.260434  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961047;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:02.100944Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 34.093764  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961048;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:02.696268Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 35.598103  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961047;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:05.615810Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 37.173114  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961048;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:06.151904Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    50
# Query_time: 28.598367  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961057;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:07.045412Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    31
# Query_time: 29.057474  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961057;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:07.394053Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    36
# Query_time: 45.976699  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961041;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:07.978248Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    37
# Query_time: 37.481260  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961050;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:08.055354Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 5.888271  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961082;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:08.301612Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 6.200100  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961082;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:08.731629Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    13
# Query_time: 40.455303  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961048;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:08.904245Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 30.890796  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961058;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:09.032158Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    52
# Query_time: 26.592075  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961062;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:09.270777Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    74
# Query_time: 7.187724  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961082;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:09.289370Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 30.022909  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961059;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:09.366377Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   101
# Query_time: 28.671486  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961060;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:09.427484Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 6.730327  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961082;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:09.592389Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 28.917304  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961060;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:09.644477Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    58
# Query_time: 29.983161  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961059;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.161035Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    56
# Query_time: 29.294038  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961060;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.344207Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    19
# Query_time: 30.684559  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961059;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.356972Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    25
# Query_time: 29.952878  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961060;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.725795Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 47.920640  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961042;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:10.730158Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 33.232423  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961057;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.927646Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 28.485770  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961062;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:10.964294Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    62
# Query_time: 5.268610  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961085;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:11.683833Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    45
# Query_time: 32.362751  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961059;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:11.718192Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 27.779538  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961063;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '5ab289f0-ca93-4779-9f91-a1de9686e565' AND belong = true);
# Time: 2023-06-17T00:18:11.814620Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    81
# Query_time: 33.688161  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961058;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:12.013576Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 29.989454  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961062;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:12.337520Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    49
# Query_time: 33.873635  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961058;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:12.386706Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    86
# Query_time: 51.395270  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961040;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:12.514630Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 27.755003  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961064;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '861511c5-b4a0-47d1-87f6-98c1f335209e' AND belong = true);
# Time: 2023-06-17T00:18:12.616158Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    82
# Query_time: 30.276476  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961062;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:12.733341Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 31.455544  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961061;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:12.892461Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    36
# Query_time: 5.415517  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961087;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:12.948155Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 30.103824  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961062;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:13.171765Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    42
# Query_time: 31.137444  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961062;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:13.445384Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 28.733973  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961064;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '4812cfec-6fe1-498c-86e3-5d38062dcdb2' AND belong = true);
# Time: 2023-06-17T00:18:13.551392Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   103
# Query_time: 36.022506  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961057;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:13.672055Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    65
# Query_time: 5.610838  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961088;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:13.903478Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    50
# Query_time: 7.740144  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961086;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:13.962371Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    91
# Query_time: 50.708032  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961043;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:14.202660Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 26.982262  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961067;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:14.399171Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    17
# Query_time: 32.035751  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961062;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:14.499029Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 5.594719  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961088;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:14.500179Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    31
# Query_time: 7.454689  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961087;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:14.500467Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    37
# Query_time: 6.513686  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961087;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:14.549818Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    99
# Query_time: 6.247952  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961088;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:14.552213Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    13
# Query_time: 5.757925  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961088;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:14.646794Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    68
# Query_time: 32.539011  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961062;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:14.681570Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 32.022540  Lock_time: 0.000000 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961062;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:14.852167Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    78
# Query_time: 34.566439  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961060;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:14.918276Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    76
# Query_time: 54.384791  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961040;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:14.990332Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   100
# Query_time: 33.257975  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961061;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:15.176527Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    72
# Query_time: 31.109220  Lock_time: 0.000012 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961064;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:15.260840Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    24
# Query_time: 26.000734  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961069;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'aa11e1b8-5554-4a8a-9bf3-d4964b430c6e' AND belong = true);
# Time: 2023-06-17T00:18:15.321021Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    58
# Query_time: 5.676256  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961089;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:15.333910Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    41
# Query_time: 33.472210  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961061;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:15.416042Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    46
# Query_time: 5.715610  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961089;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:15.488868Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    20
# Query_time: 5.895098  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961089;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:15.691553Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   107
# Query_time: 33.216948  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961062;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:15.763918Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    48
# Query_time: 53.425635  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961042;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:15.875072Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    52
# Query_time: 6.839467  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961089;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:15.935583Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    54
# Query_time: 54.063245  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961041;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:16.085772Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    28
# Query_time: 28.224137  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961067;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:16.159767Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    79
# Query_time: 31.459447  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961064;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '11069b67-0b77-4ded-8a0b-d760d3d2a7a0' AND belong = true);
# Time: 2023-06-17T00:18:16.245579Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    22
# Query_time: 31.498595  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961064;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '59b12321-3b47-44ce-aac6-73d634205b6c' AND belong = true);
# Time: 2023-06-17T00:18:16.485528Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    57
# Query_time: 53.986190  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961042;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:16.489979Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   102
# Query_time: 56.306295  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961040;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:16.495677Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    80
# Query_time: 29.018087  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961067;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:16.787196Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    56
# Query_time: 6.625875  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961090;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.015596Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    47
# Query_time: 5.292693  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961091;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.040287Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 6.304774  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961090;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.045239Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    32
# Query_time: 56.496119  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961040;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:17.171072Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 5.124009  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961092;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.400105Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    89
# Query_time: 29.397020  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961068;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '88dd0246-df7e-4249-a43b-794a99402a67' AND belong = true);
# Time: 2023-06-17T00:18:17.474162Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 53.152205  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961044;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:17.521699Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    44
# Query_time: 32.997743  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961064;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:17.585999Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 6.640786  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961090;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.807999Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 6.020371  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961091;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.984467Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    38
# Query_time: 5.247189  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961092;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:17.988908Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    64
# Query_time: 5.020089  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961092;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:18.065112Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    86
# Query_time: 5.198644  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961092;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:18.752692Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   108
# Query_time: 54.438761  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961044;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:18.787574Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    98
# Query_time: 31.168195  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961067;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:19.148183Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 5.811676  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961093;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:19.151344Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    42
# Query_time: 5.975898  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961093;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:19.257091Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 33.084362  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961066;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:19.257458Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 33.428091  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961065;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:19.279099Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    15
# Query_time: 33.285503  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961065;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:19.641452Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    67
# Query_time: 47.669602  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961051;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:19.965654Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 50.146332  Lock_time: 0.000003 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961049;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:20.046525Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    94
# Query_time: 5.358621  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961094;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:20.074713Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 5.872409  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961094;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:20.086097Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    40
# Query_time: 31.443470  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961068;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:20.137245Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   109
# Query_time: 36.251282  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686961063;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T00:18:20.274175Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    53
# Query_time: 58.767843  Lock_time: 0.000007 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961041;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:20.294805Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    27
# Query_time: 5.794856  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961094;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:20.426586Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    39
# Query_time: 51.297012  Lock_time: 0.000000 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961049;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:20.829811Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    60
# Query_time: 50.030494  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961050;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:20.861053Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    37
# Query_time: 6.352136  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961094;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:20.875275Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    43
# Query_time: 50.321997  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961050;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:20.917299Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    31
# Query_time: 6.416579  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961094;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:21.298198Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    55
# Query_time: 31.029664  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961070;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:21.524266Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    29
# Query_time: 33.310287  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961068;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'e4261fbc-4850-4394-b19d-12f61f9ee622' AND belong = true);
# Time: 2023-06-17T00:18:22.113634Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    77
# Query_time: 5.072925  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:22.204085Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    88
# Query_time: 52.628018  Lock_time: 0.000003 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961049;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:22.473628Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    96
# Query_time: 51.551103  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961050;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:22.491273Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    83
# Query_time: 51.640526  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961050;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:22.737537Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    57
# Query_time: 5.700376  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:22.780727Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    21
# Query_time: 36.321784  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961066;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:23.066560Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 5.894726  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:23.364486Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 7.009823  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961096;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:23.374932Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    84
# Query_time: 5.564072  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:23.530030Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    11
# Query_time: 51.489819  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961052;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:23.643576Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 35.563812  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961068;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'd389cf8e-c278-420e-ae50-ae9ec97444e0' AND belong = true);
# Time: 2023-06-17T00:18:24.028195Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    34
# Query_time: 53.369534  Lock_time: 0.000005 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961050;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:24.168084Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    73
# Query_time: 5.015224  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961099;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:24.236998Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    33
# Query_time: 5.098253  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961099;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:24.260199Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    18
# Query_time: 6.785504  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:24.452410Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    87
# Query_time: 36.179701  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961068;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'd8cf1859-5197-4a9e-9641-4e6617353bd2' AND belong = true);
# Time: 2023-06-17T00:18:24.757783Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    44
# Query_time: 7.121400  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.087059Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    17
# Query_time: 5.014617  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961100;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.152877Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    35
# Query_time: 5.895012  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961099;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.166309Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    66
# Query_time: 7.517698  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961097;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.459933Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    75
# Query_time: 37.933741  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961067;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:25.515037Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    61
# Query_time: 32.119754  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961073;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:25.951959Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    98
# Query_time: 6.166546  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961099;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.952242Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    97
# Query_time: 5.877444  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961100;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:25.955985Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    93
# Query_time: 33.774211  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961072;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:26.000671Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    71
# Query_time: 5.990326  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961100;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:26.329573Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    53
# Query_time: 5.579171  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961100;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:26.534974Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    85
# Query_time: 37.276879  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961069;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:26.755007Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    59
# Query_time: 55.649052  Lock_time: 0.000002 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961051;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:27.073913Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    92
# Query_time: 37.812144  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961069;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:27.149634Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    10
# Query_time: 32.692084  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961074;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'e91d5c59-4087-4273-970a-e97dbc1411b1' AND belong = true);
# Time: 2023-06-17T00:18:27.156846Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:   105
# Query_time: 33.440644  Lock_time: 0.000002 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961073;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = '9ebf5abf-9de7-4b75-beb0-e623b1b6fea9' AND belong = true);
# Time: 2023-06-17T00:18:27.243720Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    26
# Query_time: 34.207812  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961073;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:27.655532Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    30
# Query_time: 30.246895  Lock_time: 0.000003 Rows_sent: 1  Rows_examined: 3444678
SET timestamp=1686961077;
SELECT department_name FROM department WHERE department_id = (SELECT department_id FROM department_role_member WHERE user_id = 'test-user-id' AND belong = true);
# Time: 2023-06-17T00:18:27.718730Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    51
# Query_time: 55.658465  Lock_time: 0.000005 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961052;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:28.569554Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    70
# Query_time: 57.148160  Lock_time: 0.000001 Rows_sent: 16  Rows_examined: 6003288
SET timestamp=1686961051;
SELECT match_group_id FROM match_group_member WHERE user_id = 'test-user-id';
# Time: 2023-06-17T00:18:29.019986Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    21
# Query_time: 6.231329  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961102;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:29.733296Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    69
# Query_time: 5.079012  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961104;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:29.742241Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    63
# Query_time: 6.377522  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961103;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:29.789767Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    12
# Query_time: 6.436456  Lock_time: 0.000000 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961103;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
# Time: 2023-06-17T00:18:29.793283Z
# User@Host: mysql[mysql] @  [192.168.96.3]  Id:    14
# Query_time: 6.148012  Lock_time: 0.000001 Rows_sent: 1  Rows_examined: 300002
SET timestamp=1686961103;
SELECT user_id, user_name, office_id, user_icon_id FROM user ORDER BY RAND() LIMIT 1;
```