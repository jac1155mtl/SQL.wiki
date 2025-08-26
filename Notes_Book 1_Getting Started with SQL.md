# CHAPTER 1 UNDERSTANDING RELATIONAL DATABASES
SQL is the international standard language used in conjuction with relational databases. Relational databases are the dominant form of data storage throught the world.

Different data storage strategies have been used over the years, each having their own strengths and weaknesses. The strengths of the relational model overshadows its weaknesses.

## 1.1 UNDERSTANDING WHY TODAY'S DATABASES ARE BETTER THAN EARLY DATABASES
Vannervar Bush conceived the idea of a database in 1945, even before the first electronic computer was built. Practical implementations of databases did not appear for a number of years after that.

### 1.1.1 IRREDUCIBLE COMPLEXITY
Any software system that performs a useful function is complex. Any nontrivial computer application has two major components: the program and the data. Developers have some control over the location of the complexity, in the program or the data part.

### 1.1.2 MANAGING DATA WITH COMPLICATED PROGRAMS
In the earliest applications of computers to problems, all the complexity resided in the program. The data consisted of one data record of fixed length after another, stored sequentially in a file. This is called a *flat file* data structure.

> Defn. *flat file* data structure: one data record of fixed length after another, stored sequentially in a file.

An example of data organized in a flat file structure: 
```
Harold Percival 26262 S. Howard Mill Road, Westminster CA92683
Jerry Appel 32323 S. River Lane Road Santa Ana CA92705
Adrian Hansen 232 Glenwood Court Anaheim CA92640 
...
```

|Advantages|Disadvantages|
|----------|-------------|
|**Storage requirements are minimized.** In the early days of electronic computers, storage was relatively expensive, so system designers were highly motivated to accomplish their tasks using as little space as possible.|**Updating the data's structure can be a huge task.** If the metadata about the structure of the data is in the program rather than the data itself, all the programs that have access that data must be modified whenever the data structure is changed.|
|**Operations on the data can be fast.** The program interacts directly with the data, no DBMS in the middle.|**Flat file systems provide no protection of individual data elements.**|
||**Speed can be compromised.** Accessing records in a large flat file can actually be slower than a similar access in a database because flat file systems do not support indexing.|
||**Portability becomes an issue,** When hardware becomes obsolete and the system must be migrated. All the applications will have to be changed to reflect the new way of accessing the data.| 

>Abbr. DMBS: Database management system.
### 1.1.3 MANAGING DATA WITH SIMPLE PROGRAMS

The major selling point of database systems is that the metadata resides on the data end of the system rather than the program. The program makes *logical* requests for data and the DBMS translates those logial requests into commands that go out to the physical storage hardware. 

> Defn. *logical* request: asking for a specific piece of information, but not specifying the location on the hard disk.

|Advantages|Disadvantages|
|----------|-------------|
|Programs are unaffected when the physical details of where the data is stored changes.|Placing a DBMS in between the application program and the data slows down operations on that data.|
|Portability across platforms is easy as long as the DBMS used by the first platform is also available on the second. Generally, you do not need to change the programs at all to accomodate various platforms.|Databases take up more space on disk storage than the same amount of data would take up in a flat file system. This is due to the fact that metadata is stored along with data.|

### 1.1.4 WHICH TYPE OF ORGANIZATION IS BETTER?
The answer is not quite so simple. To change to a more modern database system requires rewriting all applications from scratch and reorganizing all the data. As a result, legacy flat file systems continue to exist because switching is not feasible. 

## 1.2 DATABASES, QUERIES AND DABATASE APPLICATIONS
A flat file system is not really very much like a haystack, but it does lack structure - in order to find a particular record in such a file, you must use tools that lie outside of the file itself.

### 1.2.1 MAKING DATA USEFUL
For a collection of data to be useful, you must be able to easily and quickly retrieve the particular data you want. One way to make this happen is to store the data in a logical structure. 

### 1.2.2 RETRIEVING THE DATA YOU WANT - AND ONLY THE DATA YOU WANT
There are four types of operations that people perform on a collection of data:
- Data entry is done only once
- Changes to exisiting data are made relatively infrequently
- Data is deleted only once
- Retrieval of data is performed frequently and often repeated

If you could optimize only one operation performed on a collection of data, that one operation should be data retrieval. Modern DBMSs put a great deal of effor into making retrievals fast. 

Retrievals are performed by queries. A modern DBMS analyzes a query that is presented to it and decides how best to perform it.

___
##### THE FIRST DATABASE SYSTEM
The first true database system IMS was developed by IBM in the 1960s in support of NASA's Apollo moon landing program. Flat file systems were out of the question.

>Abbr. IMS: Information Management System.

>Abbr. IBM: International Business Machines Corporation

___

## 1.3 EXAMINING COMPETING DATABASE MODELS

> Defn. A *database model* is a way of organizing data elements within a database.

The three database models that appeared on the scene:
- **Hierarchical:** organizes data into levels, where each level contains a single category of data, and parent-chield relationships between levels
- **Network:** organizes data in a way that avoids much of the redundancy inherent in the hierarchical model
- **Relational**: organizes data in a structured collection fo two-dimensional tables

Scientist have continued to develop database models that have been found useful in some categories of applications.

### 1.3.1 LOOKING AT THE HISTORICAL BACKGROUND OF THE COMPETING MODELS
N/A

### 1.3.2 THE HIERARCHICAL DATABASE MODEL
IMS was the first hierarchical database developed and is still in use today because IBM has continually upgraded it.

> Defn. The *hierarchical database model* organizes data into levels, where each level contains a single category of data, and parent-chield relationships between levels. Each parent item can have multiple children, but each child item can have one and only one parent.

Three relationships can occur between objects in a database:
- **One-to-one relationship:** one object of the first type is related to one and only one object of the second type.
- **One-to-many relationship:** one object of the first type is related to multiple objects of the second type.
- **Many-to-many relationship:** multiple objects of the first type are related to multiple objects of the second type.

Many-to-many relatioships are not handled cleanly in hierarchical databases.

A great strength of the hierarchical model is its high performance. Because relationships between entitities are simple and direct, retrievals from a hierarchical database are set up to take advantages of the way the data is structured can be very fast. 

it is difficult to change the structure of a hierarchical database to address new requirements. This structural rigidity is the greatest weakness of the hierarchical model. Another problem with the hierarchical model is that it requires a lot of redundancy[^1].

Even more damaging than the wasted  space from redundant data is the possibility of data corruption. Whenever multiple copies of the same data exist in a database, there is the potential for modification anomalies.

> Defn. *Modification anomaly* is an inconsistency in the data after a modification is made.

[^1]: see Fig. 1-01 and 1-02.

### 1.3.3 THE NETWORK DATABASE MODEL
A year after IMS was first run, the network database model was described. 

The designers of the *network model* opted for an architecture that does not duplicate items, but instead increases the number of relationships associated with some items[^2].

[^2]: see Fig. 1-03.

### 1.3.4 THE RELATIONAL DATABASE MODEL
In 1970, a year after the network database model, [Dr. Edgar F. "Ted" Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd), also at IBM, [published a paper](https://dl.acm.org/doi/10.1145/362384.362685) introducing the *relational database* model. 

It clearly had an advantage over the hierarchical model in that data redundancy was minimal; it had an advantage over the network model with its relatively simple relationships. Due to the complexity of the relational databse engine that it required, any implementation would be much slower than a comparable implentation of either the hierarchical or the network model. It was almost ten years before the first implementation of the relational model.

#### Defining what makes a database relational

The original definition: 
> Defn. A *relational database* must consist of two-dimensional tables of rows and columns, wher the cell at the intersection of a row and column contains an atomic value.

Each row in a table must be uniquely identifiable -- every table in a relational databse must have a *primary key*[^3].

[^3]: see Fig. 1-04.

The idea of separating closely related things from more distantly related things by dividing things up into tables was one the main factors distinguishing the relational model from the hierarchical and network models.

#### Protecting the definition of relational databased with Codd's rules

To fight the dilution of his model, Codd formulated [12 rules](https://en.wikipedia.org/wiki/Codd%27s_12_rules) that served as criteria for determining whether a database product was in fact relational.

1. **The information rule:** data can be represented only one way, as values in columns positions within rows of a table.
2. **The guaranteed access rule:** every value in a database must be accessible by specifying a table name, a column name and row. The row is specified by the value of the primary key.
3. **Systematic treatment of null values:** missing data is distinct from specific values, such as zero or an empty string.
4. **Relational online catalog:** authorized users must be able to access the database's structure (its *catalog*) using the same query language they use to access the database's data.
5. **The comprehensive data sublanguage rule:** the system must support at least one relational language that can be used both interactively and within application programs, that supports data definition, data manipulation, and data control functions. Today that one language is SQL.
6. **The view updating rule:** all views that are theoretically updatable must be updatable by the system.
7. **The system must support set-at-a-time insert, update, and delete operations:** this means that the system must be able to perform insertions, updates and deletions of multiple rows in a single operation.
8. **Physical data independence:** changes to the way data is stored must not affect the application.
9. **Logical data independence:** changes to the tables must not affect the application.
10. **Integrity independence:** integrity constraints must be specified independently from the application programs and stored in the catalog.
11. **Distribution independence:** distribution of portions of the database to various locations should not change the way applications function.
12. **The nonsubversion rule:** if the system provides a record-at-a-time interface, it should not be possible to use it to subvert the relational security or integrity constraints.

Over and above the original rules, in 1990, Codd added one more rule:

**Rule Zero:** for any system that is advertised as, or is claimed to be, a relational DBMS, that system must be able to manage databases entirely through its relational capabilities, no matter what additional capabilities the system may support.

#### Highlighting the relational database model's inherent flexibility
The architecture of a relational database is such that it is much easier to restructure a relational database than it is to restructure either a hierarchical or network database. 

### 1.3.5 THE OBJECT-ORIENTED DATABASE MODEL
> Defn. The *object-oriented database model* accommodates the storage of types of data that do not easily fit into the categories handled by relational databases.

The OODBMSs were developed primarily to handle nontext, nonnumeric data such as graphical objects. A relational DBMS typically does not do a good job with such (so-called complex) data types. An OODBMS uses the same data model as object-oriented programming languages (e.g. Java, C++ and C\#) and works well with such languages.

>Abbr. OODBMS: Object-oriented database management system

### 1.3.6 THE OBJECT-RELATIONAL DATABASE MODEL
> Defn. The *object-relational model* is a merger of the relational and object models, and it is designed to capture the strengths of both, while leaving behind their major weaknesses.

An object-relational database is a relational database that allows user to create and use new data types that are not part of the standard set of data types provided by SQL. These new types were added to the SQL:1999 specification.

Current relational DBMSs are actually object-relational DMBS rather than pure relational DMBSs.

### 1.3.7 THE NONRELATIONAL NOSQL MODEL
The NoSQL model stores data as documents, instead of tables. It is designed to work with data that is not rigidly structured. 

This model is particularly appropriate for large systems consisting of clusters of servers. Because the NoSQL model stores all related data in the same document, queries for large amounts of data can be quicker than in traditional databases.

## 1.4 WHY THE RELATIONAL MODEL WON

- The earliest implementation of relational DBMSs were slow performers.
- Most business managers were reluctant to try something new when they were already familiar with one or the other of the older technologies.
- Data and applications that already existed for an existing database system would be very difficult to convert to work with a relational DBMS.
- Employees would have to learn an entirely new way of dealing with data.

mind Databases structured according to the heirarchical and network models had excellent performance, they were difficult to maintain. 

The performance improvements in processors, memories and hard disk combined to dramatically improve the performance of relational database systems, making them more competitive with hierarchical and network systems.

# CHAPTER 2 MODELING A SYSTEM
SQL is the language that you use to create and operate on relational databases. Before you can do that database creation, you must first create a conceptual model for the system to built. In order to develop a database system that delivers the results, performance and reliability that the users need, you must understand in a highly detailed way what those need are. 

After perfecting the model through much dialog with the user, you need to translate the model into something that can be implemented with a relational database.

## 2.1 CAPTURING THE USERS' DATA MODEL
the whole purpose of a database is to hold useful data and enable one or more people to selectively retrieve and use the data they want. more often than not, people's ideas of what should be included in the database and what they want to get out of it are not terribly precise. the concepts each interested party may have in mind comes from their own data models. when all those data models from various users are combined, they become one (huge) data model.

to build a database system that meets the needs of the users, you must understand this collective data model.

beyond understanding the data model, you must help clarify it so that it can become the basis for a useful database system. 

### 2.1.1 IDENTIFYING AND INTERVIEWING STAKEHOLDERS
the first step in discovering the users' data model is to find out who the users are. 

identifying the database users goes beyond the people who actually sit in front of a PC and run your database application. you need to find these people, interview them, and find out how they envision the system. try to gain as complete an understanding of the current situation as possible:

- if the functions to be performed by the new system are already being performed, by either a manual system or an obsolete computerized system, explain how the current system works?
- what do the users like about the current system?
- what do the users not like about the current system?
- what is the motivation for moving to a new system?
- what desirable features are missing from what they have now?
- what annoying aspects of the current system are frustrating them?

### 2.1.2 RECONCILING CONFLICTING REQUIREMENTS
as the set of stakeholders will be diverse, so will their ideas of what the system should be and do. if such ideas are not reconciled, you run the risk of developing a system that is not satisfactory to anybody.

it is your responsibility as the database developer to develop a consensus. as part of your responsiblity, you need to separate the stated requirement of the stakeholders into three categories:
- **mandatory:** a feature that is absolutely essential. the system would be of limited value without it
- **significiant:** a feature that is important and that adds greatly to the value of the system
- **optional:** a feature that would be nice to have, but is not actually needed.

you need to convince all the stakeholders that their cherished features that fall into the optional category must be deleted or changed if they conflit with someone else’s mandatory or significant feature. also, some stakeholders have more clout than others. you must be sensitive to this.

### 2.1.3 OBTAINING STAKEHOLDER BUY-IN
one way or another, you will have to convince all the stakeholders to agree on one set of features that will be included in the system you are planning to build. get it in writing. enumerate everything that will be provided in a formal Statement of Requirements, and then have every stakeholder sign off on it.

## 2.2 TRANSLATING THE USERS' DATA MODEL TO A FORMAL ER MODEL
after you outline a coherent users’ data model in a clear, concise, concrete form, the real work begins. you must transform that model into a relational model that serves as the basis for a database. a helpful technique is to first translate it into one of several formal modeling systems that clarify the various entities in the users’ model and the relationships between them. probably the most popular of these formal modeling techniques is the ER model.

>Abbr. ER model: Entity-Relationship model.

in order to design a relational database properly, you must have a good understanding of database structure.
  
### 2.2.1 ER MODELING TECHNIQUES
in 1976, six years after Dr. Codd published the relational model, [Dr. Peter Chen](https://en.wikipedia.org/wiki/Peter_Chen) [published a paper](https://dl.acm.org/doi/10.1145/320434.320440) introducing the ER model. 

>N.B. The ER model was an important factor in turning theory into practice because one of the strengths of the ER model is its generality. 

Any ER model, big or small, consists of four major components: entities, attributes, identifiers, and relationships.

#### Entities
>Defn. an *entity* is something that the user can identify and that they want to keep track of. a group of entities with common characteristics is called an *entity class*. any one example of an entity class is an *entity instance*.

#### Attributes
>Defn. aspects of an entity are referred to as *attributes*.

#### Identifiers
in order to do anything with data, you must be able to distinguish one piece of data from another. that means each piece of data must have an identifying characteristic that is unique. in the context of a relational database, a “piece of data” is a row in a two-dimensional table. 

|ER Model       |Relational Database|
|:---:          |:---:              |
|Entity Class   |Table              |
|Entity Instance|Row                |
|Attribute      |Column             | 

nonunique identifiers are also possible.

another way, however is to use a *composite identifier* which is a combination of several attributes that together are sufficient to uniquely identify a record.

#### Relationships 
any nontrivial relational database contain more than one table. when you have more than one table, the question arises as to how the tables relate to each other. relationships can differ in the number of entities that they relate.

##### Degree-Two Relationships
>Defn. *degree-two relationships* are ones that relate one entity directly to one other entity. degree-two relationships are also called *binary* relationships[^4].

[^4]: see Fig. 2-03.

degree-two relationships are the simplest possible relationships and just about any system that you likely want to model consists of entities connected by degree-two relationships, although more complex relationships are possible.

there three kinds of binary relationships:
- **One-to-one (1:1) relationship:** relates one instance of one entity class to one instance of a second entity class
- **One-to-many (1:N) relationship:** relates one instance of one entity class to multiple instances of a second entity class
- **Many-to-many (N:M) relationship:** relates multiple instances of one entity class to multiple instances of a second entity class

many-to-many relationships can be very confusing are not well represented by the two-dimensional table architecture of a relational database. consequently, such relationships are almost always converted to simpler one-to-many relationships before they are used to build a database

##### Complex Relationships
*degree-three* relationships are possible, but rarely occur in practice. relationships of degree higher that three probably mean you need to redesign your system to use simpler relationships.

>Tip. altough it is possible to build a system with such relationships, it is probably better in most cases to restructure the system in terms of binary relationships.

### 2.2.2 DRAWING ER DIAGRAMS
>Defn. systems represented by the ER model are unversally depicted in the form of diagrams. these are called *ER diagrams*.

>Defn. for ER models, *cardinality* is the number of entity instances in a entity class.

In the context of relational databases, a relationship between two tables has two cardinalities of interest: the cardinalities of the two tables. we look at these two cardinalities in two primary ways: maximum cardinality and mimimum cardinality.

##### Maximum Cardinality
>Defn. the *maximum cardinality* of one side of a relationship shows the largest number of entity instances **that can be** on that side of the relationship.

##### Minimum Cardinality
>Defn. the *minimum cardinality* shows the least number of entity instances that can be on that side of the relationship. 

in some cases, the least number of entity instances that can be on one side of a relationship can be zero. in other cases, the minimum cardinality could be one or more.

in an ER diagram, the slash mark on the side of an entity class denotes a mimimum cardinaly of *mandatory*, meaning at least one instance must exist. the oval on the side of an entity class denotes a mimium cardinality of *optional*[^5].

[^5]: see Fig. 2-08. 

>N.B. minimum cardinality is often difficult to determine. you’ll need to question the users very carefully and explore unusual cases before deciding how to model minimum cardinality.

if the minimum cardinality of one side of a relationship is mandatory, that means the cardinality of that side is at least one, but might be more.

>Tip. primarily, you are interested in whether the minimum cardinality on a side of a relationship is either mandatory or optional and less interested in whether a mandatory minimum cardinality has a value of one or more than one. the difference between mandatory and optional is the difference between an entity exists or not.

### 2.2.3 UNDERSTANDING ADVANCED ER MODEL CONCEPTS
subtle differences in the way users model their system can modify the way minimum cardinality is modeled.

more complex situations are bound to arise.

##### Strong Entities and Weak Entities
all entities are not created equal. 

>Defn. an entity that does not depend on any other entity for its existence is considered a *strong entity*

strong entities are represented in ER diagrams as rectangles with sharp corners.

>Defn. any entity that is existense-dependent on another entity is a *weak entity*.

in an ER diagram, a weak entity is represented with a box that has rounded corners. the diamond that shows the relationship between a weak entity and its corresponding strong entity also has rounded corners.[^6].

[^6]: see Fig. 2-11.

##### ID-Dependent Entities
>Defn. a special case of a weak entity is one that depends on a strong entity not only for its existence, but also for its identity. this is called an *ID-dependent entity*.

##### Supertype and subtype entities
in some databases, you may find some entity classes that might actually share attributes with other entity classes. 

Supertype/subtype relationships borrow the concept of *inheritance* from object-oriented programming. the attributes of the *supertype entity* are inherited by the subtype entities. each *subtype entity* has additional attributes that it does not necessarily share with the other subtype entities.

in an ER diagram, the `$\epsilon$` next to each relationship line signifies that the lower entity is a subtype of the higher entity. the curved arc with a number 1 at the right represents the fact that every member of supertype entity must be a member of one of the subtypes entities. it is possible in some models that an element could be a member of a supertype without being a member of any of the subtypes[^7].

[^7]: see Fig. 2-13.

the supertype and subtypes entities in the ER model correspond to supertables and subtables in a relational database. A supertable can have multiple subtables and a subtable can have multiple supertables. the relationship between a supertable and a subtable is always one-to-one.

##### Incorporating Business Rules
sometimes you may not find important business rules written down anywhere. they may just be things that everyone in the organization understands. it is important to conduct an in-depth interview of everyone involved to fish out any business rules that people failed to mention when the job of creating the database was first described to you.

### 2.2.4 A SIMPLE EXAMPLE OF AN ER MODEL
N/A

### 2.2.5 A SLIGHTLY MORE COMPLEX EXAMPLE
N/A

### 2.2.6 PROBLEMS WITH COMPLEX RELATIONSHIPS
it is common practice to convert a many-to-many relationship into two one-to-many relationships, both connected to a new entity that lies between the original two. you can make that conversion with no loss of accuracy and the problem of how to store things disappears. 

### 2.2.7 SIMPLIFLYING RELATIONSHIPS USING NORMALIZATION
even after you elimate all the many-to-many relationships in an ER model, there can still be problems if you have not conceptualized your entities in the simplest way. the next step in the design procress is to examine your model and see if adding, changing or deleting data can cause incosistencies or even outright wrong information to be retained in your database. such problems are called *anomalies*. this process of model adjustment is called *normalization*.

### 2.2.8 TRANSLATING AN ER MODEL INTO A RELATIONAL MODEL
after you’re satisfied that your ER model is not only correct but economical and robust, the next step is to translate it into a relational model. the relational model is the basis for all relational DBMS.

# CHAPTER 3 GETTING TO KNOW SQL
in the early days of RDBMSs there was no standard language for performing relational operations on data. Differences in syntax and functionality made it impossible for a person using the language of one RDBMS to operate on data that had been stored by another RDBMS.

>Abbr. RDBMS: relational database management system.
 
## 3.1 WHERE SQL CAME FROM
The world was introduced to a fully realized RDBMS by a small startup company named Relational Software Inc. headed by Larry Ellison. Relational’s product, Oracle, is still the leading RDBMS on the market today.

In the process of developing its SQL/DS RDBMS product, IBM created a language, codenamed SEQUEL. 

>Abbr. SEQUEL: Structured English QUery Language.

IBM’s legal department flagged a possible copyright issue with the name SEQUEL. In response, management elected to drop the vowels.

## 3.2 KNOWING WHAT SQL DOES
SQL is a software tool designed to deal with relational database data. It does far more than just execute queries. You can also use SQL to create and destroy databases, as well as modify their structure. You can add, modify and delete data with SQL. Even with all that capability, SQL is still considered only a *data sublanguage*.

SQL is specifically designed for dealing with relational databases and thus does not include a number of features needed for creating useful applications programs. As a result, to create a complete application - one that handles queries as well as provides access to a database - you must write the code in one of the general-purpose languages and embed SQL statements within the program whenever it communicates with the database.

## 3.3 THE ISO/IEC SQL STANDARD

>Abbr. ISO: International Organization for Standardization.
>Abbr. IEC: International Electrotechnical Commission.

In the early 1980s, IBM started using SQL in its first relational database product. Smaller companies in the DBMS industry in an effort to be compatible with IBM’s offering, modeled their languages after SQL: SQL became a de facto standard. In 1986 SQL became a standard du jure when when ANSI issued the SQL-86 standard. The SQL standard has been continually updated since then. Along the way, the standard became accepted internationally and became an ISO/IEC standard. The internationalization of the SQL standard means that database developers all over the world talk to their databases in the same way.

>Abbr. ANSI: American National Standards Institute.

## 3.4 KNOWING WHAT SQL DOES NOT DO
In the 1930s, computer scientist and mathematician [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) defined a very simple machine that could perform any computation that could be performed by any computer imaginable, regardless of how big and complex. this simple machine has come to be known as a *universal Turing machine*. Any computer that can be shown to be equivalent to a universal Turing machine is said to be *Turing-complete*. All modern computers are Turing-complete. Similarly, a computer language capable of expressing any possible computation is said to be Turing-complete. Practically all popular programming languages, including C, C#, C++, Java, and many more are Turing-complete. SQL is not.

>N.B. Whereas ISO/IEC standard SQL is not Turing-complete, DBMS vendors have added extension to their versions wich *are* Turing-complete. Thus the version of SQL that you are working with may or many not be Turing-complete.

Because standard SQL is not Turing-complete, you cannot write an SQL program to perform a complex series of steps. On the other hand, programming languages such as C and Java do not have the data-manipulation facilites that SQL has, so you cannot write a program with them that will efficiently operate on database data. There are several ways to solve this dilemma:

- Combine the two types of language by embedding SQL statements within a program written in a host language such as C.
- Have the C program make calls to SQL modules to perform data-manipulation functions.
- Create a new language that includes SQL, but also incorporates those structures that would make the language Turing-complete.

All three of these solutions are offered by one or another of the DBMS vendors.

## 3.5 CHOOSING AND USING AN AVAILABLE DBMS IMPLEMENTATION
A number of RDBMS are currently available and they all include a versionf SQL that adheres more or less closely to the ISO-IEC standard SQL.

In addition, in most cases, the vendors do not *want* to be 100 percent compliant with the standard. They like to include useful features that are not in the standard in order to make their product more attractive to developers.

___
#### WHAT’S A DATABASE?
To keep things clear in your mind, remember the following distinctions:

- A *database* is a structured collection of integrated records. In other words, it it the data, but organized in a structured way.
- A *database application* is a computer program that operates on a database, which enables users to maintain the database and query it for needed information.
- A *DBMS* is the engine that controls access to a database.

Databases applications must work through a DBMS in order to access the database.
___

### 3.5.1 MICROSOFT ACCESS
Microsoft Access is an entry-level DBMS with which developers can build relatively small and simple databases and database applications. You can build databases and database applications using Access without ever seeing SQL.

Access does include an implementation of SQL and you can use it to query your databases but Microsoft does not encourage its use. Instead they prefer that you use the graphical database creation and manipulation tools and use the query-by-example interface to ask questions of your database.

Microsft Access runs under any of the Microsoft Windows operating systems as well as Apple’s OS X but not under Linux or any other non-Microsoft operating system.

### 3.5.2 MICROSOFT SQL SERVER
Microsoft SQL Server is Microsoft’s entry into the enterprise database market. It runs only under one the various Microsft Windows operating systems. Unlike Microsoft Access, SQL Server requires a high level of expertise in order to use it at all. Users interact with SQL Server using T-SQL which adheres quite closely to the syntax of ISO/IEC standard SQL.

>Abbr. T-SQL: Transact-SQL.

### 3.5.3 IBM DB2
DB2 is a flexible product that runs on Windows and Linux PCs on the low end all the way to IBM’s largest mainframes. As with Microsft SQL Server, to use DB2 effectively, a developer must have received extensive training and considerable hands-on experience.

### 3.5.4 ORACLE DATABASE
Oracle Database is another DBMS that runs on PCs running the running the Windows, Linux or MAC OS X operating system. Oracle SQL is highly compliant with SQL:2016.

### 3.5.5 SYBASE SQL ANYWHERE
Sybase SQL Anywhere is a high-capacity, high-performance DBMS compatible with databases originally built with Microsft SQL Server, IBM DB2, Oracle and MySQL as well as a wide variety of popular application-development languages. It features a self-tuning query optimizer and dynamic cache sizing.

>N.B. Tuning queries can make a big difference in their executing time.

### 3.5.6 MYSQL
MySQL is the most widely used open source DBMS. 

One amazing feature of MySQL is that it offers multiple ways of storing and managing data which they call *storage engines*. The most feature-rich of these is the InnoDB storage engine which provides many of the advanced database features found in commerical database such as the Microsoft SQL Server. The compliance of the MySQL InnoDB storage engine is comparable to that of Microsoft SQL Server.

Another popular storage engine is the MyISAM storage engine, which is particularly noted for its speed, especially for simple data queries, making it a popular choice for web-based applications.

>Tip. Since the purchase of MySQL by Oracle, the original developers of MySQL have started a new open-source database project named MariaDB which is mostly a clone of MySQL with just a few feature difference.

### 3.5.7 POSTGRESQL  
PostgreSQL is another open source DBMS and it is generally considered to be more robust than MySQL and more capable of supporting large enterprise-wide applications.

# CHAPTER 4 SQL AND THE RELATIONAL MODEL
Although SQL was developed to work with a RDBMS, it is not entirely consistent with the relational model. However, it is close enough and in many cases, it even offers capabilities not present in the relational model. Certain important terms and concepts may have slightly different meanings in the (practical) SQL world as opposed to the (theoretical) relational database world. 

## 4.1 SETS, RELATIONS, MULTISETS AND TABLES
The relational model is based on the mathematical discipline known as *set theory*. 
>Defn. In set theory, a *set* is defined as a collection of unique objects -- duplicates are not allowed.

This carries over to the relational model.
>Def. A *relation* is defined as a collection of unique objects called *tuples* -- no duplicates are allowed among tuples.

In SQL, the equivalent of a relation is a table. However, tables are not exactly relations, in that tables can have duplicate rows. Tables in relational database are not modeled on the sets of set theory but rather on *multisets* which are similar to sets except they allow duplicate objects.

Although a relation is not exactly the same thing as a table, the terms are often used interchangeably. The attributes and tuples of a relation are strictly equivalent to the columns and rows of a table.

Formally, an SQL relation is a two-dimensional table that has the following characteristics:
- Every cell in the table contains a single value, if it contains any value at all. Repeated groups and arrays are not allowed as values.
- All the entries in any column must be of the same kind.
- Each column has a unique name.
- The order of the columns does not matter.
- The order of the rows does not matter.
- No two rows may be identical.

If and only if a table meets all these criteria, it is a relation. If a table fails to meet one or more of the criteria, it is still a table in the loose sense but it is not a relation.

## 4.2 FUNCTIONAL DEPENDENCIES
Functional dependencies are relationships between or among attributes. 
>E.g. If you know a customer's zip code, the state can be obtained by a simple lookup because each zip code resides in one and only one state. 

This means the attribute STATE is *functionally dependent* on ZIPCODE or that ZIPCODE *determines* STATE. ZIPCODE is called a *determinant* because it determines the value of another attribute. You denote functional dependencies as follows:
```
ZIPCODE --> STATE
``` 

A group of attributes may act as determinant:
```
(QUANTITY, PRICE) --> EXTPRICE
```
## 4.3 KEYS
>Defn. A *key* is an attribute (or group of attributes) that unqiuely identifies a tuple in a relation.

How can you reliably tell what is a key and what is not? Ask the users. The relations you build are models of the mental image that the users have of the system they are dealing with. 

>N.B. Is it possible for a relation to exist that has no key? By definition, the answer is no. Every relation must have a key. One of the characteristics of a relation is that no two rows may be exactly the same. That means that you are always able to distinguish rows from each other, although you may have to include all the relation's attributes in the key to do it.

## 4.4 VIEWS
Although the most fundamental constituent of a relational database is undoubtedly the table, another important concept is that of the virtual table or *view*. Unlike an ordinary table, a view has no physical existence until it is called upon in a query. There is no place on disk where the rows in the view are stored. The view exists only in the metadata as a definition.

From the users' viewpoint, a view looks just like a table. You can do almost everything to a view that you can do to a table. The major exception is that you cannot always update a view the same way you can update a table. The view may contain columns that are the result of some arithmetic operation on the data in columns from the tables upon which the view is based. You cannot update a column that does not 
exist in your permanent storage device. Despite this limitation, views, after they are formulated, can save you considerable work: you do not need to code the same complex query every time you want to pull data from multiple tables. Create the view once and then use it every time you need it. 

## 4.5 USERS
The users are an important part of any database system. Without the users, no data would be written into the system, no data would be manipulated, and no results would be displayed. To assure that only the people who meet your standards have access to the database system, you should have a robust security system that enables authorized users to do their job and at the same time prevents access to everyone else.

## 4.6 PRIVILEGES
A good security system not only keeps out unauthorized users, but also provides authorized users with access privileges tailored to their needs. One way of handling privileges is to assign every authorized user an authorization ID.

A second way to assign privileges is with roles, which were introduced in SQL:1999. *Roles* is simply a way for you to assign the same privileges to multiple people, and they are particularly valuable in large organizations where a number of people have essentially the same job and thus the same need for data.

## 4.7 SCHEMAS
Relational database applications typically use multiple tables. As a database grows to support multiple applications, it becomes more and more likely that an application developer will try to give one of their tables the same name as a table that already exists in the database. To get around this problem, SQL has hierarchical namespace structure. A developer can define their tables as being member of a *schema*.

___
#### THE RELATIONAL DATABASE HIERARCHY
- **Catalogs**: a database catalog comes into play only in large, complex databases that have multiple schemas.
- **Schemas**: a database schema contains metadata. This metadata includes definitions of tables, views, value ranges, indexes, users and user groups. 
- **Tables**: a database table is a set of elements organized as a two-dimensional table with horizontal rows and vertical columns.
- **Columns**: a column is a component of a database table.
___

>E.g. A DBMS that has a schema for testing, one for QA and one production.

## 4.8 CATALOGS
Organizations can be so big that if every developer had a schema for each of their applications, the number of schemas itself could be a problem. Someone might inadvertently give a new schema the same name as an existing schema. To head off this possibility, an additional level was added at the top of the namespace hierarchy. A *catalog* can contain multiple schemas, which in turn can contain multiple tables.

## 4.9 CONNECTIONS, SESSIONS AND TRANSACTIONS
A DBMS is typically divided into two main parts: a *client* side which interfaces with the user, and a *server* side which holds the data and operates on it. To operate on a database, a user must establish a *connection* between their client and the server that holds the data they want to access. You can do this with a CONNECT statement that specifies your authorization ID and names the server you want to connect to. (Most people would use the DBMS' graphical user interface to connect to a server instead of using the SQL CONNECT statement.)

>N.B. A *session* is the context in which a single user executes a sequence of SQL statements, using a single connection. A *user* can either be a person entering SQL statements at the client console, or a program running on the client machine.

A *transaction* is a sequence of SQL statements that is atomic with respect to recovery.

## 4.10 ROUTINES
*Routines* are procedures, functions or methods that can be invoked either by an SQL CALL statement or by the host language program that the SQL code is operating with. *Methods* are a kind of function used in object-oriented programming.

Routines enable SQL code to take advantage of calculations performed by the host language code and enables the host language code to take advantage of data operations performed by SQL code.

- **Externally invoked routine**: a routine written in SQL code and residing in a module located on the client, which is invoked by the host language program.
- **SQL-invoked routine**: a routine written in SQL code or the host language, residing in a module located on the server, which is invoked by SQL code.
- **External routine**: a routine written in the host language, residing in a module located on the server, which is invoked by SQL code.
- **SQL routine**: a routine written in SQL code, residing in a module located on either the server or the client, which is invoked by SQL code 

## 4.11 PATHS
A *path* in SQL, similar to a path in operating systems, tells the system in what order ot search locations to find a routine that has been invoked. For a system with several schemas, the path tells the executing program where look first, where to look next, and so on, to find an invoked routine.

# CHAPTER 5 KNOWING THE MAJOR COMPONENTS OF SQL
You can view SQL as being divided into three distinct parts, each of which has a different function:
- DDL: you can create and revise the structure (the metadata) of a database
- DML: you can operate on the data contained in the database
- DCL: you can maintain a database's security and reliability.

> Abbr. DDL: Data Definition Language

> Abbr. DML: Data Manipulation Language

> Abbr. DCL: Data Control Language

## 5.1 CREATING A DATABASE WITH DDL
You use DDL to create a database and all its structural components, including tables, views, schemas and other objects. It is also the tool that you use to modify the structure of an existing database or destroy it after you no longer need it.

### 5.1.1 THE CONTAINMENT HIERARCHY
The structure of relational databased differs from the structure of other database models, such as the hierarchical model and the network model, but there is still a definite hierarchical aspect to the structure of a relational database [^1].

[^1]: see Fig. 5-01.

Not all databases use all the available levels but larger databases tend to use more of them.

For small to moderately large databases, you need concern yourself only with tables and the columns they contain. Schemas and catalogs come into play only when you have multiple unrelated collections of tables in the same database.

### 5.1.2 CREATING TABLES
At its simplest, a database is a collection of two-dimensional tables, each of which has a collection of closely related attributes. The attributes are stored in columns of the tables. You can use the SQL CREATE statement to create a table, with its associated columns. You cannot create a table without also creating the columns. Later, using DML you can add data to the table in the form of rows.

### 5.1.3 SPECIFYING COLUMNS
The two dimensions of a table are its columns and rows. Each *column* corresponds to a specific attribute of the entity being modeled. Each *row* contains one specific instance of the entity.

```sql
create table customer(                                              (1)
    customerID  integer
    ,firstName  char(15)
    ,lastName   char(15)
    ,street     char(30)
    ,city       char(25)
    ,region     char(25)
    ,country    char(25)
    ,phone      char(13)
);
```

In the CREATE TABLE statement, you specify the name of each column and the *type* of data you want that column to contain (1). Spacing between statement elements does not matter to the DBMS. It is just to make reading the statement easier to humans.

### 5.1.4 CREATING OTHER OBJECTS
Tables are not the only things you can create with a CREATE statement. 

#### VIEWS
You create a view so that you can concentrate on some subset of a table, or alternatively on pieces of several tables. Some views draw selected columns from one table and they are *singe-table views*. Others, called *multitable views*, draw selected columns from multiple tables.

##### SINGLE-TABLE VIEW
The social committee chairperson needs the contact information for all employees but is not authorized to see anything else. You can create a view based on the EMPLOYEE table that includes only the information they need. 

```sql
create view emp_contact as
    select  employee.firstName                                      (2)
            ,employee.lastName
            ,employee.street
            ,employee.city
            ,employee.state
            ,employee.zip
            ,employee.phone
            ,employee.email
    from employee
;
```

The CREATE VIEW statement contains within it an embedded SELECT statement (2) to pull from the EMPLOYEE table only the columns desired. Now all you need to do is grant SELECT rights on the EMP_CONTACT view to the social committee chairperson. The right to look at the records in the EMPLOYEE table continues to be restricted to duly authorized personnel.

Most implementations assume that if only one table is listed in the FROM clause, the columns being selected are in that same table. You can save typing by eliminating the redundant references to the EMPLOYEE table.

```sql
create view emp_contact as
    select  firstName
            ,lastName
            ,street
            ,city
            ,state
            ,zip
            ,phone
            ,email
    from employee
;
```

> Warning. There is a danger in using the abbreviated format, however. A query may use a join operation to pull some information from this view and other information from another view or table. If the other view or table has a field with the same name, the database engine does not know which to use. It is always safe to use a fully qualified column name.

##### MULTITABLE VIEW
Although there are occasions when you might want to pull a subset of columns from a single table, a much more common scenario would be having to pull together selected information from multiple related tables and present the result in a single report. 

Suppose that you have been tasked to create an order entry system for a retail business. You can model this system with an ER diagram[^2]. The entities relate to each other through the columns they have in common.  

[^2]: see Fig. 5-02.

##### CREATING VIEWS
The first step in creating a view is to create the tables upon which the view is based. 

These tables are based on the entities and attributes in the ER model.

```sql
create table customer(
    customerID      integer     primary key                         (3)
    ,firstName      char(15)
    ,lastName       char(15)    not null
    ,street         char(30)
    ,city           char(25)
    ,state          char(25)
    ,zipcode        char(25)
    ,phone          char(13)
);
```

The first column in the code contains attributes; the second column contains data types and the third column contains *constraints* - gatekeepers that keep out invalid data. For now, all you need to know is that good design practice requires that every table has a primary key (3). 

Here is how you create the other tables:

```sql
create table product(
    productID       integer     primary key
    ,name           char(25)
    ,description    char(30)
    ,category       char(15)
    ,vendorID       integer
    ,vendorName     char(30)
);

create table invoice(
    invoiceNumber   integer     primary key
    ,customerID     integer
    ,invoiceDate    date
    ,totalSale      numeric(9,2)
    ,totalRemitted  numeric(9,2)
    ,formOfPayment  char(10)
);

create table invoice_line(
    lineNumber      integer     primary key
    ,invoiceNumber  integer
    ,productID      integer
    ,quantity       integer
    ,salePrice      numeric(9,2)
);
```

You can create a view containing data from multiple tables by joining tables in pairs until you get the combination you want.

Suppose you want a display showing the first and last names of all customers along with all the products they have bought:

```sql
create view cust_prod1 as
    select customer.firstName
            ,customer.lastName
            ,invoice.InvoiceNumber
    from customer
        join invoice using (customerID)
;

create view cust_prod2 as
    select cust_prod1.firstName
            ,cust_prod1.lastName
            ,invoice_line.productID
    from cust_prod1
        join invoice_line using (invoiceNumber)
;

create view cust_prod as
    select cust_prod2.firstName
            ,cust_prod2.lastName
            ,product.name
    from cust_prod2
        join product using (productID)
;
```

Fig. 5-03 shows the flow of information from the source tables to the final destination view. 

There will be a row in the final view for every purchase. Customers who bought multiple items will be represented by multiple lines in CUST_PROD.

#### SCHEMAS
It makes sense to place table and views that are related to each other in the same schema.

Do this with a CREATE SCHEMA statement (4).

```sql
create schema retail1;                                              (4)
```

There are a number of clauses that you can add to the CREATE SCHEMA statement specifying the owner of the schema and creating tables, views and other objects . However, you can create a schema as shown above, and create the tables and other objects that go into it later. If you do create a table later, you must specify which schema it belongs to (5):

```sql
create table retail1.customer(                                      (5)
    customerID      integer     primary key
    ,firstName      char(15)
    ,lastName       char(15)    not null
    ,street         char(30)
    ,city           char(25)
    ,state          char(25)
    ,zipcode        char(25)
    ,phone          char(13)
);
```

#### DOMAINS
A *domain* is the set of all values that a table's attributes can take on. Some implementations of SQL allow you to define domains within a CREATE SCHEMA statement. YOu can also define a domain iwth a standalone CREATE DOMAIN statement (6):

```sql
create domain color char(15)                                        (6)
    check (value is "Red" or "White" or "Blue")
;
```

When a table attribute is defined as the type COLOR, only Red, White and Blue will be accepted as legal values. This domain constraint on the COLOR attribute will apply to all tables and views in the schema that have a COLOR attribute. Domains can save you a lot of typing because you have to specify the domain constraint only once, rather than every time you define a corresponding table attribute.


### 5.1.5 MODIFYING TABLES
After you create a table, complete with a full set of attributes the SQL DDL gives you the tools to change what you have brought into existence with your original CREATE statement. The primary tool is the ALTER statement.

```sql
alter table customer
    add column email char(50)
;
```

This has the effect of adding a new column to the CUSTOMER table without affecting any of the existing columns. You can get rid of columns that are no long needed in a similar way:

```sql
alter table customer
    drop column email
;
```

The ALTER TABLE statement also works for adding and dropping constraints.

### 5.1.6 REMOVING TABLES AND OTHER OBJECTS
It is really easy to get rid of tables, views and other things that you no longer want.

```sql
drop table customer;
drop view emp_contact;
drop column email;
```

> N.B. Actually, it is not *always* that easy to get rid of something. If two tables are related with a primary key/foreign key link, a referential integrity constraint may prevent you from dropping one of those tables.

## 5.2 OPERATING ON DATA WITH DML
DML is the part of SQL that operates on the data that inhabits that structure. There are four things that you want to do with data:
- store the data in a structured way that makes it easily retrievable
- change the data that is stored
- selectively retrieve information that responds to a need that you currently have
- remove data from the database that is no longer needed

Adding, updating, and deleting data are all relatively straightforward operations. Retrieving the exact information you want out of the vast store of data not relevant to your current need can be more complicated.

### 5.2.1 RETRIEVING DATA FROM A DATABASE
The one operation that you are sure to perform on a database more than any other is the retrieval of needed information. 

The SQL SELECT statement is the primary tool for extracting whatever information you want. In its simplest form, a SELECT statement returns all the data in all the rows and column in whatever table you specify (7).

```sql
select product.* from product;                                      (7)
```

The asterisk is a wildcard character that means *everything*. 

You can restrict the result set that is returned by specifying the columns you want to see (8) and by restricting the rows returned with a WHERE clause (9).

```sql
    select product.productID
            ,product.productName
            ,product.InStock                                        (8)
    from product
    where product.category = 'guitar'                               (9)
;
```

> N.B. The above query is called an *ad hoc query* because it is something you can type in from your keyboard, execute and get an immediate answer. If it is a question that will be asked repeatedly, you should consider putting the preceding SQL code into a procedure that you can incorporate into an application program.

### 5.2.2 ADDING DATA TO A TABLE
#### ADDING DATA THE DULL AND BORING WAY (TYPING IT IN)
The dullest and most boring way to enter data into a database is to enter one record at a time, using SQL INSERT statements. It works if you have no alternative way to enter the data.

```sql
insert into customer(
    customerID
    ,firstName
    ,lastName
    ,street
    ,city
    ,state
    ,zipcode
    ,phone
)

values(
    :vcustid
    ,'Abe'
    ,'Lincoln'
    ,'1600 Pennsylvania Avenue NW'
    ,'Washington'
    ,'DC'
    ,'20500'
    ,'202-555-1414'
);
```

#### ADDING INCOMPLETE RECORDS
Sometimes, you might want to add a record to a table before you have data for all the record's columns. As long as you have the primary key and data for all the columns that have a NOT NULL or UNIQUE constraint, you can enter the record. You can enter such a partial record now and fill in the missing information later.

```sql
insert into customer(
    customerID
    ,firstName
    ,lastName
)

values(
    :vcustid
    ,'Abe'
    ,'Lincoln'
);
```

> N.B. A NOT NULL constraint on a column raises if you (or your  data entry person) leave that particular column blank. A UNIQUE constraint gets similarly upset if you enter a value into a field that duplicates an already existing value in that same field.

#### ADDING DATA IN THE FASTEST AND MOST EFFICIENT WAY: BYPASSING TYPING ALTOGETHER
Keying in a succession of SQL INSERT statements is the slowest and most tedious way to enter data into a database table. 

In order to make the clerks' life easier, someone has to write programs that process the data coming in from keyboards, data entry pads and bar code scanners and sends it to a database. Those programs are typically written in a general-purpose language and incorporate SQL statements that are then used in the actual "conversation" with the database.

### 5.2.3 UPDATING DATA IN A TABLE
For a database to be useful, it must be capable of rapid change to match the rapidly changing piece of the world that it models.

This means that in addition to add new records to a database table, you also need to be able to update the records that it already contains. You do this with an UPDATE statement. With an UPDATE statement, you can change a single row in a table, set of rows that share one mor more characteristics, or all the rows in the table.

___
##### Syntax. UPDATE statement

```sql
update table_name
    set column_1  = expression_1
        ,column_2 = expression_2
        ,...
        ,column_n = expression_n
    [where predicates]
;
```

- the SET clause specifies which columns will get new values and what those new values will be
- the optional WHERE clause specifies which rows the update applies to.
___

Now suppose that the cost of bike helmets increases to \$22:

```sql
update product
    set cost = 22.00
    where name = "Bike helmet"
;
```

> Tip. Because there is only one such row, only one is changed. If there is a possibility that more than one product might have the same name, you might erroneously update a row that you did not intend, along with the one that you did. To avoid this problem, assuming you know the primary key PRODUCTID of the item you want to change, you should use the PRODUCTID in the WHERE clause:

```sql
update product
    set cost = 22.00
    where productID = 1664
;
```

You may want to update a select group of rows in a table. To do that, you specify a condition in the WHERE clause of your update, that applies to the rows you want to update and only the rows you want to update. E.g. management decides that the Helmets category should be renamed Headgear, to include hats and bandanas:

```sql
update product
    set category = 'Headgear'
    where product.category = 'Helmets'
;
```

Now suppose management decides it would be more efficient to lump headgear and gloves together into a single category named Accessories.

```sql
update product
    set category = 'Accessories'
    where product.category = 'Headgear' or product.category = 'Gloves'
;
```

The decision is made that the company is actually in the active-wear business.

```sql
update product
    set category = 'Active-wear'
;
```

### 5.2.4 DELETING DATA FROM A TABLE
The larger your database gets, the slower retrievals become. If much of the data consists of rows that you'll never need to access again, it makes sense to get rid of it. 

With SQL this is easy to do. First decide whether you need to archive the data that you are about to delete, and save it in that location. After that is taken care of, deletion can be as simply as:

```sql
delete from transaction
    where transaction.transdate < '2019-01-01'
;
```

### 5.2.5 UPDATING VIEWS DOES NOT MAKE SENSE
If you want to update a view, updating the underlying table will accomplish your intent and avoid problems in the process. Consider a view that draws salary and commission data from the SALESPERSON table:

```sql
create view totalpay(employeeName ,pay) as
    select salesperson.employeeName
            ,salesperson.salary + salesperson.commission as pay     (10)
    from salesperson
;
```

The virtual PAY column is created by adding the values in the SALARY and COMMISSIONS columns in the SALESPERSON table (10). This is fine as long as you do not ever need to update the virtual PAY column like this:

```sql
update totalpay 
    set pay = pay + 100
;
```

The data in the TOTALPAY view is not stored as such on the system. It is stored in the SALESPERSON table and the SALESPERSON table does not have a PAY column.

In this case, you do not really want to update PAY. You probably want to update SALARY since COMMISSION is based on actual sales. 

Another source of potential problems can be views that draw data from more than one table. If you try to update such a view, even if expressions are not involved, the database engine may get confused about which of the underlying tables to apply the update to.

> N.B. The lesson here is that altough it is possible to update views, it is generally not a good practice to do so. Update the underlying tables instead, even if it causes you to make a few keystrokes.


## 5.3 MAINTAINING SECURITY IN DCL
DCL consists of statements that protect your data from misuse, misappropriation, corruption and destruction. 

### 5.3.1 GRANTING ACCESS PRIVILEGES
Most organizations have several different kinds of data with several different levels of sensitivity.

You have complete control over who has access to the various elements of a database, as well as what level of access they have, by using the GRANT statement which gives you a fine-grained ability to grant specific privileges to specific individuals to well-defined groups of individuals.

```sql
grant select on pricelist to public;
```

### 5.3.2 REVOKING ACCESS PRIVILEGES
The REVOKE statement does the job. Its syntax is almost indentical to the syntax of the GRANT statement. Only its action is reversed.

```sql
revoke select on pricelist from public;
```

### 5.3.3 PRESERVING DATABASE INTEGRITY WITH TRANSACTIONS
Two problems that can damage database integrity are

- **System failures:** suppose you are performing a complex, multistep operation on a database when the system goes down. Some changes have been made to the database and others have not. After you get back on the air, the database is no longer in the condition it was in before you started your operation, and it is not yet in the condition you hoped to achieve at the end of your operation. It is in some unknown intermediate state that is most surely wrong.
- **Interaction between users:** When two users of the database are operating on the same data at the same time, they can interfere with each other. This interference can slow them both down or, even worse, the changes each makes to the database can get mixed up, resulting in incorrect data being stored. 

The common solution to both these problems is to use transactions. A *transaction* is a unit of work that has both a beginning and an end. If a transaction is interrupted between the beginning andd the end, after operation resumes, all the changes to the database made during the transaction are reversed in a ROLLBACK operation, returning the database to the condition it was in before the transaction started. Now the transaction can be repeated, assuming whatever caused the interruption can be corrected.

Transactions can also help eliminate harmful interactions between simultaneous users. If one user has access to a resource, such as a row in a database table, other users cannot access that row until the first user's transaction has been completed with a COMMIT operation.

# CHAPTER 99 GOOD PROGRAMMING PRACTICES

1. Most implementations assume that if only one table is listed in the FROM clause, the columns being selected are in that same table. You can save typing by eliminating the redundant references to the EMPLOYEE table.

```sql
create view emp_contact as
    select  firstName
            ,lastName
            ,street
            ,city
            ,state
            ,zip
            ,phone
            ,email
    from employee
;
```

> Warning. There is a danger in using the abbreviated format, however. A query may use a join operation to pull some information from this view and other information from another view or table. If the other view or table has a field with the same name, the database engine does not know which to use. It is always safe to use a fully qualified column name.

2. Altough it is possible to update views, it is generally not a good practice to do so. Update the underlying tables instead, even if it causes you to make a few keystrokes.