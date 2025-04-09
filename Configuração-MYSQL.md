Testado no último MariaDB na altura da escrita:

1. Criar base de dados
```sql
CREATE DATABASE reservasalas;
```

2. Criar utilizador

Para criar um utilizador com uma pass, é necessário fazer hash a essa pass (deve de haver uma maneira melhor de fazer isto).
```sql
SELECT PASSWORD('salaspass');
+-------------------------------------------+
| PASSWORD('salaspass')                     |
+-------------------------------------------+
| *578426C47759A6B2C85BD6C9E5683EFF3423390E |
+-------------------------------------------+
```
A hash é a que lá está.
```
CREATE USER 'salasuser' IDENTIFIED BY PASSWORD '*578426C47759A6B2C85BD6C9E5683EFF3423390E';
```

3. Dar privilégios ao utilizador
```sql
GRANT ALL PRIVILEGES ON reservasalas.* TO 'salasuser';
Query OK, 0 rows affected (0.001 sec)

FLUSH PRIVILEGES;
```

Feito. Agora deve de estar funcional.