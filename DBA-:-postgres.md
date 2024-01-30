# Postgres on mac

## Hotkeys:
```
\q
\l
\du
\u
```

##### default user: home
`psql `

##### specific user 'postgres'
`psql postgres`

##### Create new user with postgres user:
```
CREATE ROLE newUser WITH LOGIN PASSWORD ‘password’;
ALTER ROLE newUser CREATEDB;
```

###### login with new user
`psql postgres -U newuser`

