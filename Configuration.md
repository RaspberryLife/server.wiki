The configuration for the server is done via a few config files in the `resource` directory.
Note that for now the database configuration is provided by `hibernate.cfg.xml` for the hibernate library, but the configuration for the MySQL connection is stored in `rbl_config.xml`.

## Host / database name
To set the database name for the initialization edit `rbl_config.xml`.
More spefically edit the section
```
<database>
    <host>localhost</host>
    <port>3306</port>
    <db>serverdatabase</db>
    <user>root</user>
    <password></password>
</database>
```
to your needs.
This configuration will be used to check if a database exists and to create it if not.

In a second step adapt these settings to `hibernate.cfg.xml`.
Modifiy the following section with the same properties.
```
<!-- Database setup -->
<property name="hibernate.connection.url">jdbc:mysql://localhost/serverdatabase</property>
<property name="hibernate.connection.username">root</property>
<property name="hibernate.connection.password"></property>
```

This configuration will be used to write and read data from the database.

## Hibernate
Since the server uses Hibernate to persist data, you might find it helpful to edit its configuration.

So far only the base configuration is tested. Make changes with care.

Editing the property
```
<property name="hibernate.hbm2ddl.auto">create</property>
```
will have no effect since it is overwritten by the server programmatically.
