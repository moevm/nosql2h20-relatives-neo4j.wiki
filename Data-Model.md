# Схема БД
### Graph representation
![](https://img11.postila.ru/resize?w=451&src=%2Fdata%2F8d%2Fed%2Fd3%2Fae%2F8dedd3aec856924adb4794869ae5e03b4040561443bb57a7fd8d30962a15e74e.png)
### NOSQL
```
<Relationship id=1
nodes=(
<Node id=4 labels=frozenset({'Давыдовы'}) 
properties={'firstName': 'Анатолий', 'lastName': 'Давыдов', 
'bornDate': neo4j.time.DateTime(1973, 11, 26, 0, 0, 0.0), 
'middleName': 'Николаевич', 'socialStatus': 'менеджер', 'id': 4}>, 
<Node id=5 labels=frozenset({'Давыдовы'}) 
properties={'firstName': 'Александр', 'lastName': 'Давыдов',
'bornDate': neo4j.time.DateTime(1973, 11, 26, 0, 0, 0.0),
'middleName': 'Анатольевич', 'socialStatus': 'ученик-студент', 'id': 5}>) 
type='DirectRelative' properties={}>
```