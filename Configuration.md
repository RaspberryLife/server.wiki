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

## Email

Sending email is currently under development.

The testconfiguration is done via
```
<email>
    <admin>peter.moesenthin@gmail.com</admin>
    <sender>
    <email>rbltestuser01@gmail.com</email>
    <pw>DELETE PASSWORD BEFORE COMMIT</pw>
    </sender>
</email>
```
in `rbl_config.xml`.

## Serial connection

Edit the section
```
<serial>
    <baudrate>9600</baudrate>
    <data_bits>8</data_bits>
    <stop_bits>1</stop_bits>
    <parity>0</parity>
    <message_byte_length>34</message_byte_length>
    <override_port></override_port>
</serial>
```
in `rbl_config.xml`. You can adjust connectivity to the used serial hardware by changing the paramteres
*  `baudrate` for the connectivity speed.
*  `override_port` if the serial connection should ne handled on another port.
Other parameters should stay the same due to internal handling.
