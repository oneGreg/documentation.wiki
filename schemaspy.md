## Document a database schema
### download
schemaspy-6.1.0.jar
mysql-connector-java-8.0.30.jar 

### execute
```
# read more at https://schemaspy.readthedocs.io/en/latest/configuration/commandline.html#commandline
java -jar schemaspy-6.1.0.jar -imageformat svg -t mysql -host localhost -db myDb -s myDb -u root -p test -dp mysql-connector-java-8.0.30.jar -o ./DB_Documentation

```

```
HOST=localhost 
SCHEMA=myDb
DATABASE=myDb 
USER=root
PASSWORD=test
# read more at https://schemaspy.readthedocs.io/en/latest/configuration/commandline.html#commandline
java -jar schemaspy-6.1.0.jar -imageformat svg -t mysql -host $HOST -db $SCHEMA -s $SCHEMA -u $USER -p $PASSWORD -dp mysql-connector-java-8.0.30.jar -o ./DB_Documentation

```