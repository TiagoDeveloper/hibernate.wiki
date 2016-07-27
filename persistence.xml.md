#persistence.xml


Arquivo de configuração do JPA. 

```
<properties>
  <property name="javax.persistence.jdbc.driver" value="com.mysql.jdbc.Driver"/>
  <property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost/agenda"/><!-- agenda é o nome da base de dados-->
  <property name="javax.persistence.jdbc.user" value="root"/>
  <property name="javax.persistence.jdbc.password" value="vertrigo"/>
			
  <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5InnoDBDialect" />
  <property name="hibernate.show_sql" value="true" />
  <property name="hibernate.format_sql" value="true" />
  <property name="hibernate.hbm2ddl.auto" value="update" /><!-- com o value update ele modifica as tabelas de acordo com a Entity e com o value create ele sobrescreve  -->
</properties>

```