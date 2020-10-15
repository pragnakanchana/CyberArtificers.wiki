All the business logic is written in Java and Hibernate is the object-relational mapping tool used.

Initially, an empty maven project is created using jersey Archetype. 

Later a package called com.dto is created in **src/main/java** in JavaResoures followed by creating three DTO classes for Customer, Professional and Services. 

In order to use hibernate and MySQL, the following dependencies were included in **pom.xml** file.

		`<dependency>`

			`<groupId>org.glassfish.jersey.containers</groupId>`
			`<artifactId>jersey-container-servlet-core</artifactId>`
			`<!-- use the following artifactId if you don't need servlet 2.x compatibility -->`
			`<!-- artifactId>jersey-container-servlet</artifactId -->`

		`</dependency>`

		`<dependency>`
			`<groupId>org.glassfish.jersey.inject</groupId>`
			`<artifactId>jersey-hk2</artifactId>`
		`</dependency>`

		`<!-- uncomment this to get JSON support <dependency> <groupId>org.glassfish.jersey.media</groupId> `
			`<artifactId>jersey-media-json-binding</artifactId> </dependency> -->`
		`<!-- https://mvnrepository.com/artifact/org.glassfish.jersey.media/jersey-media-json-jackson -->`

		`<dependency>`
			`<groupId>org.glassfish.jersey.media</groupId>`
			`<artifactId>jersey-media-json-jackson</artifactId>`
			`<version>2.27</version>`
		`</dependency>`

		`<!-- https://mvnrepository.com/artifact/org.glassfish.jersey.media/jersey-media-multipart -->`
		`<dependency>`
			`<groupId>org.glassfish.jersey.media</groupId>`
			`<artifactId>jersey-media-multipart</artifactId>`
			`<version>2.27</version>`
		`</dependency>`

		`<dependency>`
			`<groupId>org.glassfish.jersey.media</groupId>`
			`<artifactId>jersey-media-json-jackson</artifactId>`
			`<version>2.27</version>`
		`</dependency>`


		`<dependency>`
			`<groupId>com.googlecode.json-simple</groupId>`
			`<artifactId>json-simple</artifactId>`
			`<version>1.1</version>`
		`</dependency>`


		`<dependency>`
			`<groupId>javax</groupId>`
			`<artifactId>javaee-api</artifactId>`
			`<version>7.0</version>`
		`</dependency>`



		`<!-- https://mvnrepository.com/artifact/org.hibernate/hibernate-core -->`
		`<dependency>`
			`<groupId>org.hibernate</groupId>`
			`<artifactId>hibernate-core</artifactId>`
			`<version>4.1.4.Final</version>`
		`</dependency>`

		`<dependency>`
			`<groupId>org.hibernate</groupId>`
			`<artifactId>hibernate-validator</artifactId>`
			`<version>5.2.1.Final</version>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.hibernate</groupId>`
			`<artifactId>hibernate-validator-annotation-processor</artifactId>`
			`<version>5.2.1.Final</version>`
		`</dependency>`

		`<!-- https://mvnrepository.com/artifact/javax.mail/mail -->`
		`<dependency>`
			`<groupId>javax.mail</groupId>`
			`<artifactId>mail</artifactId>`
			`<version>1.4</version>`
		`</dependency>`

		`<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->`
		`<dependency>`
			`<groupId>mysql</groupId>`
			`<artifactId>mysql-connector-java</artifactId>`
			`<version>8.0.16</version>`
		`</dependency>`


Later tag **@Entity** is added to all the classes to automate the process of table creation and **@Id @GeneratedValue** are added to make one instance variables as primary key and to auto-increment it. 

Next to it, mappings are added based on the relation between the tables created.
 
Creating REST API has the following steps to implement.
* Define the hibernate.cfg.xml (Hibernate Configuration file). This is where we create a JDBC connection to our MYSQL Database by writing username, password. And to establish a connection we need to specify the version of MySQL by including .cj while declaring the driver class...

            `<property name = "hibernate.connection.driver_class">com.mysql.cj.jdbc.Driver</property>`

Followed by creating a database name and including the connection URL in the file...

            `<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/cyberartificers</property>`



* Define the path in index.jsp.
* With the exact same path (included in index.jsp), create a method in Resource.java and a method in its respective DAO class is called. 
* Create a DAO for that respective DTO class and define a method to call hibernate method.
* In hibernate method, the query is written to access the database.

