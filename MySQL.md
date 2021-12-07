## 2021/12/07 Mac 启动/停止/重启mysql服务
- 启动MySQL服务: `sudo /usr/local/mysql/support-files/mysql.server start`
- 停止MySQL服务: `sudo /usr/local/mysql/support-files/mysql.server stop`
- 重启MySQL服务: `sudo /usr/local/mysql/support-files/mysql.server restart`

参考页面: https://www.cnblogs.com/tonyzt/p/11675581.html

## 2021/12/07 Mac sql_mode=only_full_group_by解决办法

- 创建/etc/my.cnf
- 添加内容
```
[mysqld]
sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION

[mysql]
init-command="set sql_mode='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION'"
```

参考页面: https://blog.csdn.net/livebecauseofyou/article/details/79196989
