```ini
[mysqld]
slow_query_log = true
slow_query_log_file = /var/log/mysql-slow.sql
long_query_time = 1
```

```
/usr/sbin/mysqld, Version: 8.0.33 (MySQL Community Server - GPL). started with:
Tcp port: 3306  Unix socket: /var/run/mysqld/mysqld.sock
Time                 Id Command    Argument
# Time: 2023-06-17T10:32:08.895350Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    93
# Query_time: 2.680899  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
use app;
SET timestamp=1686997926;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:32:08.895474Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    13
# Query_time: 18.368294  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686997910;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:32:08.895350Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   105
# Query_time: 2.673781  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686997926;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:32:25.156182Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    60
# Query_time: 1.334355  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686997943;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:32:44.827252Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 1.348995  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686997963;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.424298Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 1.310213  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.437990Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    36
# Query_time: 1.296574  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.489930Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    54
# Query_time: 1.345242  Lock_time: 0.000025 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.552212Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    44
# Query_time: 1.404007  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.571345Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    58
# Query_time: 1.420115  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.596601Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    28
# Query_time: 1.459564  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.628329Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    55
# Query_time: 1.513605  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.673855Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    29
# Query_time: 1.559930  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:26.681144Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    33
# Query_time: 1.540850  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998005;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:33.817150Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   108
# Query_time: 1.002688  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:33.958141Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    21
# Query_time: 1.018525  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.058287Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    87
# Query_time: 1.279477  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.089460Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    22
# Query_time: 1.308928  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.157676Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    47
# Query_time: 1.230453  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.165268Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    61
# Query_time: 1.220402  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.185241Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    84
# Query_time: 1.243090  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.246186Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   109
# Query_time: 1.218391  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998013;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.340178Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    91
# Query_time: 1.391742  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.344314Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    58
# Query_time: 1.401794  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.347426Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    75
# Query_time: 1.402291  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.349110Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    13
# Query_time: 1.378730  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.356489Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    67
# Query_time: 1.397757  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.360244Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    50
# Query_time: 1.437494  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.370524Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    82
# Query_time: 1.417472  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.375026Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    95
# Query_time: 1.450108  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.402682Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    48
# Query_time: 1.447393  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.404795Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    24
# Query_time: 1.462967  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.406673Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    49
# Query_time: 1.453965  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.427080Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    74
# Query_time: 1.482060  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.428777Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    97
# Query_time: 1.502602  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.440658Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 1.600218  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.450317Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    88
# Query_time: 1.641271  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.464732Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 1.657711  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.474321Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   102
# Query_time: 1.530181  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.512977Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    64
# Query_time: 1.657302  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.529787Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    25
# Query_time: 1.669559  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.549674Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    30
# Query_time: 1.627323  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.558923Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    52
# Query_time: 1.635706  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.573261Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    15
# Query_time: 1.632670  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.585537Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   101
# Query_time: 1.628149  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.722986Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    72
# Query_time: 1.871964  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.760979Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 1.807217  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:34.799360Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    53
# Query_time: 1.993760  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:34.850628Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    86
# Query_time: 1.915456  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE kana LIKE '%常務%';
# Time: 2023-06-17T10:33:35.093636Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    37
# Query_time: 2.232921  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.097548Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    62
# Query_time: 2.226451  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.220310Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    69
# Query_time: 2.409394  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.245357Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    18
# Query_time: 2.409480  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.294677Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    38
# Query_time: 2.494157  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.332040Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    83
# Query_time: 2.543211  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.426185Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 2.522176  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.455701Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    12
# Query_time: 2.547817  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998012;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:35.846223Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 1.290997  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.016943Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 1.445767  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.052890Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    88
# Query_time: 1.506490  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.440013Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    95
# Query_time: 1.875104  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.573603Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    30
# Query_time: 2.020829  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.639907Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    62
# Query_time: 1.522628  Lock_time: 0.000003 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.789984Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    72
# Query_time: 2.000724  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.809522Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    53
# Query_time: 1.728539  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.884811Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    52
# Query_time: 2.301214  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.958032Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    15
# Query_time: 2.372219  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:36.987294Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   102
# Query_time: 2.410931  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.029905Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    37
# Query_time: 1.809601  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.129728Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    64
# Query_time: 2.574293  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.145643Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    49
# Query_time: 2.560253  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.150806Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   101
# Query_time: 2.500868  Lock_time: 0.000004 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.216424Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    65
# Query_time: 4.147499  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:37.255423Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 2.469298  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.293253Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    69
# Query_time: 2.063887  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.302893Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    25
# Query_time: 2.730647  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998014;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.462540Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    86
# Query_time: 2.400283  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.471412Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 1.910055  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.477400Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    38
# Query_time: 1.931328  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.483196Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    18
# Query_time: 2.139411  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:37.933385Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 2.049862  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:38.070276Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    12
# Query_time: 2.504929  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998015;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:38.555475Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 2.492261  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998016;
SELECT user_id FROM user WHERE mail LIKE '%常務%';
# Time: 2023-06-17T10:33:40.089456Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    55
# Query_time: 7.159997  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:41.490655Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   106
# Query_time: 8.599425  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:42.708519Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 5.382741  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:43.030482Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    81
# Query_time: 10.128462  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:43.641836Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    40
# Query_time: 10.543146  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.055384Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    44
# Query_time: 11.127614  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.465815Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    50
# Query_time: 10.050826  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.476438Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    80
# Query_time: 11.413409  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.530487Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   107
# Query_time: 11.640150  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.552428Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    63
# Query_time: 11.472480  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.598652Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    27
# Query_time: 11.406538  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.659008Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    68
# Query_time: 11.590489  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.718340Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    94
# Query_time: 11.580185  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.838162Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    93
# Query_time: 11.737574  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:44.991792Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    46
# Query_time: 12.093157  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.163556Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    78
# Query_time: 12.138594  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.174746Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    34
# Query_time: 12.269895  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.189734Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    70
# Query_time: 12.043173  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.269895Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    17
# Query_time: 12.204141  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.326781Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    32
# Query_time: 12.394456  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.338592Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    15
# Query_time: 8.309675  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.383842Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    56
# Query_time: 12.448644  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.404046Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    85
# Query_time: 12.302156  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.416800Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    77
# Query_time: 12.349907  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.567921Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    76
# Query_time: 12.531030  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.602781Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    47
# Query_time: 11.410610  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.655215Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    42
# Query_time: 12.768003  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.668877Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    98
# Query_time: 11.889676  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.684047Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    89
# Query_time: 11.986790  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.698746Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    73
# Query_time: 12.812426  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.724225Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    26
# Query_time: 12.600999  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.805525Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    60
# Query_time: 12.914017  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.809155Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    51
# Query_time: 12.748859  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.832818Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    29
# Query_time: 12.899033  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.856676Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    28
# Query_time: 12.741536  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.862716Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    58
# Query_time: 11.518362  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.865233Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    59
# Query_time: 12.800694  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.939794Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   111
# Query_time: 12.812605  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:45.993944Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    16
# Query_time: 12.882261  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.076506Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    66
# Query_time: 12.945430  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.092443Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    92
# Query_time: 13.198212  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.114130Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    20
# Query_time: 12.323951  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.194778Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    82
# Query_time: 11.736707  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.244266Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    99
# Query_time: 13.251185  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.275608Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    48
# Query_time: 11.865333  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.370286Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    54
# Query_time: 13.441493  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.464867Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   100
# Query_time: 13.346668  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.473736Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    45
# Query_time: 13.406520  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.483078Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    90
# Query_time: 13.596527  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.594139Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   110
# Query_time: 13.661601  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.618546Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   103
# Query_time: 13.687000  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.706690Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    24
# Query_time: 12.243821  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.779908Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    79
# Query_time: 13.890927  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.799909Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    87
# Query_time: 12.730979  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.805764Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    21
# Query_time: 12.803635  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.810135Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    65
# Query_time: 9.558290  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.833495Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    39
# Query_time: 13.737727  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.848223Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    33
# Query_time: 13.740068  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.859278Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    41
# Query_time: 13.962973  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.885855Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   104
# Query_time: 13.015450  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.918142Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   105
# Query_time: 14.031325  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.930198Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    96
# Query_time: 13.236885  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:46.975241Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    61
# Query_time: 12.809929  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.005623Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    43
# Query_time: 13.968265  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.013538Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    22
# Query_time: 12.887366  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.058712Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    57
# Query_time: 14.001558  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.090271Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   108
# Query_time: 13.248435  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.091792Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    74
# Query_time: 12.626560  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.104560Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    36
# Query_time: 14.174722  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998012;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.136603Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    35
# Query_time: 14.076308  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.212685Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    19
# Query_time: 13.440369  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998013;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.264259Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    75
# Query_time: 12.865696  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.316706Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 9.791355  Lock_time: 0.000479 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.416499Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    30
# Query_time: 10.842822  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.441239Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    84
# Query_time: 13.226895  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.553166Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    13
# Query_time: 13.158816  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.805843Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    37
# Query_time: 10.686611  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.876295Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 9.271988  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998018;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:47.950836Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    72
# Query_time: 11.109563  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.055460Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    69
# Query_time: 10.694182  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.063956Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    27
# Query_time: 3.449586  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.078309Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   109
# Query_time: 13.812944  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.112501Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    88
# Query_time: 11.725736  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.345965Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    91
# Query_time: 13.981746  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.350222Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    97
# Query_time: 13.908926  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.394688Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    67
# Query_time: 13.996394  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998014;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.535877Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   102
# Query_time: 11.389685  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.660130Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   101
# Query_time: 11.293653  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.683292Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    53
# Query_time: 11.811542  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.739419Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    86
# Query_time: 11.273204  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.767482Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    83
# Query_time: 12.368822  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.869603Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    62
# Query_time: 12.209408  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.933549Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 5.771089  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998023;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:48.957311Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    64
# Query_time: 11.784173  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.019468Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 11.023141  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.239096Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    25
# Query_time: 11.908348  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.316172Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    95
# Query_time: 12.753776  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.338222Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    49
# Query_time: 11.838987  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.374308Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    52
# Query_time: 12.479182  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998016;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.457820Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    12
# Query_time: 10.897664  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998018;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.561742Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    38
# Query_time: 11.933500  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998017;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.639963Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    18
# Query_time: 11.565792  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998018;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.682364Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    34
# Query_time: 4.406143  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.859757Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    78
# Query_time: 4.598969  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:49.920157Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    80
# Query_time: 5.402659  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.012634Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   106
# Query_time: 8.256187  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998021;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.215757Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    81
# Query_time: 7.078006  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998023;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.244865Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    55
# Query_time: 10.138334  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998020;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.309784Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   107
# Query_time: 5.771567  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.311859Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    76
# Query_time: 4.577805  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:50.917509Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    68
# Query_time: 6.075873  Lock_time: 0.000003 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:51.610462Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 1.259678  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:51.675142Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    87
# Query_time: 1.290794  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:51.932817Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 1.491696  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:51.957818Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    15
# Query_time: 6.587838  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:52.261627Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    61
# Query_time: 1.279399  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:52.522974Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    63
# Query_time: 7.769386  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:52.630525Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    16
# Query_time: 2.377750  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:52.700927Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 2.269306  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:52.729203Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    46
# Query_time: 7.358436  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:52.738618Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    52
# Query_time: 2.383983  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:52.877312Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    92
# Query_time: 2.628398  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:52.963045Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    62
# Query_time: 2.571031  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.079668Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    18
# Query_time: 2.620220  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.137547Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    30
# Query_time: 2.699592  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.145668Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    49
# Query_time: 2.726438  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.166842Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    99
# Query_time: 2.882063  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.230534Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    44
# Query_time: 9.142957  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:53.314599Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    81
# Query_time: 2.446627  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.344870Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    64
# Query_time: 3.005206  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.375916Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    93
# Query_time: 8.524428  Lock_time: 0.000004 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:53.408288Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    86
# Query_time: 2.523275  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.428722Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    24
# Query_time: 3.004442  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.433934Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    34
# Query_time: 2.455801  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.473627Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    59
# Query_time: 3.024532  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.523522Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   111
# Query_time: 2.710811  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.600636Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    75
# Query_time: 3.172936  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.650914Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    68
# Query_time: 2.672060  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.675324Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    35
# Query_time: 1.865551  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.710362Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    80
# Query_time: 2.764161  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.728082Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    95
# Query_time: 3.299293  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.775124Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    33
# Query_time: 2.834331  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.784515Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    38
# Query_time: 3.553656  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.870528Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    79
# Query_time: 2.950883  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.909383Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    89
# Query_time: 2.833719  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.917788Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    88
# Query_time: 3.647475  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.919070Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    42
# Query_time: 2.991812  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.968086Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    73
# Query_time: 2.985724  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:53.974089Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    13
# Query_time: 2.076398  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.016192Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    69
# Query_time: 3.106539  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.064148Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   106
# Query_time: 3.033931  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.077512Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    57
# Query_time: 3.077455  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.084246Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    54
# Query_time: 3.183435  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.089418Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    58
# Query_time: 3.136718  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.090465Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    65
# Query_time: 3.190977  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.139972Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    53
# Query_time: 3.169701  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.161906Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    70
# Query_time: 8.784329  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:54.184571Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    97
# Query_time: 3.311207  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.201785Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    87
# Query_time: 1.864375  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.205684Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   107
# Query_time: 2.771795  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.246114Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    83
# Query_time: 1.997960  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.274627Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   109
# Query_time: 3.254087  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.299884Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    60
# Query_time: 3.424487  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.365158Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    43
# Query_time: 3.428305  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.411089Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    78
# Query_time: 3.337826  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.413188Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    27
# Query_time: 3.938608  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.420101Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    19
# Query_time: 3.556305  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.465303Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    14
# Query_time: 2.397722  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.488220Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    50
# Query_time: 10.018747  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:54.504455Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    20
# Query_time: 3.127633  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.514692Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   104
# Query_time: 3.549943  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.536830Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   105
# Query_time: 3.396643  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.541911Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    12
# Query_time: 3.517139  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.563174Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    76
# Query_time: 3.632636  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.566646Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   103
# Query_time: 3.602924  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.571319Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    29
# Query_time: 3.318126  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.590204Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    40
# Query_time: 10.922511  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998023;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:54.592344Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    31
# Query_time: 3.688093  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.596860Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    84
# Query_time: 3.070390  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.608188Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    77
# Query_time: 3.749536  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.636782Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    51
# Query_time: 3.753952  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.682934Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    91
# Query_time: 3.728710  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.686122Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    15
# Query_time: 1.964456  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.696475Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    45
# Query_time: 3.808259  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.742436Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    72
# Query_time: 2.842440  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.751254Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    96
# Query_time: 2.980432  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.761720Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    37
# Query_time: 3.059841  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.766791Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    22
# Query_time: 2.919673  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.794219Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   108
# Query_time: 3.647812  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.863228Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    90
# Query_time: 4.001686  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.865084Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    82
# Query_time: 3.124656  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.970555Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    61
# Query_time: 2.688388  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.986199Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    67
# Query_time: 3.673066  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.990434Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    16
# Query_time: 2.182441  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:54.993123Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    94
# Query_time: 10.183668  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998024;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:54.993917Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    23
# Query_time: 2.019375  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.019583Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    48
# Query_time: 4.166156  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.035790Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   100
# Query_time: 4.123582  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.052415Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    26
# Query_time: 3.091865  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.060000Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    71
# Query_time: 3.234885  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.061979Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    25
# Query_time: 3.998386  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.073423Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    36
# Query_time: 3.988688  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.079591Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    32
# Query_time: 9.701124  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:55.114537Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   102
# Query_time: 3.506162  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.132170Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    98
# Query_time: 4.171997  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998030;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.137313Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    66
# Query_time: 3.879973  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.170085Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    69
# Query_time: 1.054964  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.175625Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   101
# Query_time: 3.969132  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.190973Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   110
# Query_time: 3.674266  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.209524Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    85
# Query_time: 9.649027  Lock_time: 0.000002 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:55.307174Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    41
# Query_time: 3.834797  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.389168Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    64
# Query_time: 1.225685  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.390965Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    28
# Query_time: 3.857197  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.402783Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    59
# Query_time: 1.716773  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.461905Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    55
# Query_time: 3.715840  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.490400Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    63
# Query_time: 2.495723  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.516313Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    39
# Query_time: 3.459928  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.539500Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    74
# Query_time: 3.724028  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.562471Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    30
# Query_time: 2.293875  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.599408Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    21
# Query_time: 2.867849  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998032;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.622352Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    17
# Query_time: 10.321801  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:55.629686Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    92
# Query_time: 1.374137  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.678164Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    95
# Query_time: 1.866871  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.713752Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    47
# Query_time: 3.742352  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998031;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.809179Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    52
# Query_time: 2.271631  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.842729Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    13
# Query_time: 1.553647  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:55.923608Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    38
# Query_time: 1.982219  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.020157Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    24
# Query_time: 2.397955  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.052960Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    56
# Query_time: 10.581370  Lock_time: 0.000001 Rows_sent: 30  Rows_examined: 3444677
SET timestamp=1686998025;
SELECT user_id FROM department_role_member WHERE role_id IN ('0cdddec7-6f5f-4a88-a854-7f24eaec7f70') AND belong = true;
# Time: 2023-06-17T10:33:56.060867Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    70
# Query_time: 1.675375  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.077105Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    18
# Query_time: 2.056679  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.090999Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:   106
# Query_time: 1.800673  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.097457Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    93
# Query_time: 2.474014  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.123176Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    89
# Query_time: 2.000325  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.137208Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    46
# Query_time: 2.756813  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.140157Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    75
# Query_time: 2.469975  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.166500Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    54
# Query_time: 1.581830  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.171165Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    80
# Query_time: 2.159319  Lock_time: 0.000000 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.172128Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    49
# Query_time: 2.778854  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.185695Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    57
# Query_time: 1.887975  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.206485Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    42
# Query_time: 1.628536  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.216163Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    53
# Query_time: 1.732367  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.226001Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    83
# Query_time: 1.773475  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.228030Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    27
# Query_time: 1.498179  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.235409Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    34
# Query_time: 2.077835  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.237132Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    87
# Query_time: 2.024353  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.269007Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    99
# Query_time: 2.850570  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.284022Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    86
# Query_time: 1.250741  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998035;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.297814Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    79
# Query_time: 2.284804  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.311640Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    33
# Query_time: 2.400795  Lock_time: 0.000002 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998033;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
# Time: 2023-06-17T10:33:56.362626Z
# User@Host: mysql[mysql] @  [172.25.0.4]  Id:    40
# Query_time: 1.697408  Lock_time: 0.000001 Rows_sent: 0  Rows_examined: 300001
SET timestamp=1686998034;
SELECT user_id FROM user WHERE goal LIKE '%常務%';
```