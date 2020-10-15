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