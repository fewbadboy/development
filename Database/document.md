# document

## MySQL

```sh
# 创建专用账户，不用 root
CREATE USER IF NOT EXISTS 'user'@'%' IDENTIFIED BY 'password';

# 授权业务库的 DML 权限
# % = 任何 IP 都能登录这个数据库
# WITH GRANT OPTION 允许这个用户将权限授予其他用户
# GRANT ALL PRIVILEGES ON fairy.* TO 'user'@'%' WITH GRANT OPTION;
# 10.0.0.% = 10.0.0.0 - 10.0.255.255 应用服务器所在网段
GRANT SELECT, INSERT, UPDATE, DELETE ON fairy.* TO 'fairy_app'@'10.0.1.%';
FLUSH PRIVILEGES;
```

## MongoDB

## PostgreSQL
