# Table of contents
* [Introduction](#introduction)
* [Dependencies](#dependencies)
  * [Stanford POS Tagger](#stanford-pos-tagger)
  * [JVnTextPro](#jvntextpro)
* [List of versions](#list-of-versions)

<!--- END OF TOC -->



## Introduction

This section explains how to use Maven with HeidelTime.

A basic set of dependencies to use HeidelTime in your project are the following two:

```xml
		<dependency>
			<groupId>org.apache.uima</groupId>
			<artifactId>uimaj-core</artifactId>
			<version>2.8.1</version>
		</dependency>
		<dependency>
			<groupId>org.github.heideltime</groupId>
			<artifactId>heideltime</artifactId>
			<version>2.0.1</version>
		</dependency>
```


## Dependencies

Beyond basic functionality, some of HeidelTime's functionality necessitates additional dependencies.

### Stanford POS Tagger

In order to process documents in Arabic (or other languages that the Stanford POS Tagger supports), you will need to add Stanford's CoreNLP package as a dependency:

```xml
		<dependency>
			<groupId>edu.stanford.nlp</groupId>
			<artifactId>stanford-corenlp</artifactId>
			<version>3.3.1</version>
		</dependency>
```

### JVnTextPro

In order to use JVnTextPro as a preprocessor for Vietnamese documents, you may need to include the following packages into your Maven manifest:

```xml
		<dependency>
			<groupId>args4j</groupId>
			<artifactId>args4j</artifactId>
			<version>2.32</version>
		</dependency>
		<dependency>
			<groupId>com.dbtsai.lbfgs</groupId>
			<artifactId>lbfgs</artifactId>
			<version>0.1</version>
		</dependency>
```


## List of versions

An overview of released HeidelTime versions can be found here:
http://mvnrepository.com/artifact/com.github.heideltime/heideltime
