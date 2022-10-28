## connect using the mysql client
```
mysql --host=localhost --port=13306 --user=myname --password=password mydb
```

## use a client in a docker instance
```
docker-compose exec db mysql -u root -p
```