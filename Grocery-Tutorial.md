This tutorial will give you a quick introduction of Ontop plugin for accessing a database about grocery items.

In this short tutorial you will:
* learn how to work with Ontop UI,
* understand Ontop mapping language to create some Relational-to-RDF mappings,
* make SPARQL queries and fetch the data following our domain knowledge.

The estimated completion time: **30-45 minutes**.

## Setup and Installation

The Ontop plugin is available through Protégé plugin auto-update, or by manually check at **File > Check for plugins...**. Select the "Ontop OBDA Protege Plugin" and proceed to the **Install** button. You might need to restart Protégé after the installation.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/protege-auto-update.png" width="500"/>

Next, you need to download several resources:
- [Standalone Grocery database (using H2)](https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/posc-grocery-h2.zip) -- alternative URL: https://git.io/vPjyj
- [Grocery ontology](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.owl) -- alternative URL: https://git.io/vPjSU
- (optional) [Ontop mappings](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.obda) -- alternative URL: https://git.io/vPjS8
- (optional) [Query examples](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.q) -- alternative URL: https://git.io/vPjSB

We recommend you to download and use the first two files (the non-optional ones) and follow the instructions in this tutorial. You can then check your performance by comparing the results against the given solution files.

## Running H2 Database

Unzip the posc-grocery-h2.zip and navigate to its root directory using your favorite terminal application.

In Linux or UNIX systems:
```
$ cd h2
$ ./h2.sh
```

In Windows:
```
> cd h2
> h2.bat
```

A browser window will appear with a welcoming page to H2 database. Fill out the connection parameters as below and select **Connect**.
- Saved Settings: `Generic H2 (Server)`
- Driver Class: `org.h2.Driver`
- JDBC URL: `jdbc:h2:tcp://localhost/./data/posc-groceries`
- User Name: `sa`
- Password: (leave blank)

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/posc-grocery-h2.png" width="700"/>

Our simple database has 2 tables: "CATALOG" and "STORE". Feel free to browse the table data.

## STEP 1 - Starting Ontop

Open the grocery ontology using Protégé and make sure it is the currently active ontology.

To open the Ontop tab, select **Window > Tabs > Ontop Mappings**.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/ontop-1.18.0-ui.png" width="700"/>

## STEP 2 - Installing H2 Driver

Go to **Preferences > JDBC Drivers** and select **Add**. Type the input parameters as below:
- Description: `H2 Driver`
- Class name: `org.h2.Driver`
- Driver File (jar): (Select **Browse** and point to the H2 root directory and choose h2-1.4.191.jar)

Select **OK** to finish and you should see the "H2 Driver" in the list with status "Ready".

Select **OK** to close the Preferences dialog.

## STEP 3 - Establish the Database Connection

Return to the "Ontop Mappings" tab and make sure the sub-tab "Datasource manager" is selected. Fill out the parameters which is similar to our previous H2 database setup.
- Connection URL: `jdbc:h2:tcp://localhost/./data/posc-groceries`
- Database Username: `sa`
- Database Password: (leave blank)
- Driver class: `org.h2.Driver`

Select the **Test Connection** and make sure you get a green message saying: "Connection is OK"

## STEP 4 - Creating Class Declaration Mapping

Go to the next sub-tab "Mapping manager" where we are going to create several mappings for Ontop to understand the underlying database and the semantic link to the ontology.

To create a new mapping, select the **Create** button and fill out the parameters as below and select **Accept** to save.
- Mapping ID: `Fudge Mint Cookies`
- Target (Triples Template):
```
:{UPCA} a :WalkersShortbreadItem
```
- Source (SQL Query):
```
select * from CATALOG where GROCERY_ITEM = 'Walkers Shortbread'
```

> **Observe**: It is always better to know first your data. Typing the "Source (SQL Query)" first and run **Test SQL Query** will give you a better overview about the column names and the data they hold. If you run the SQL query above, you will see that there are 4 columns returned by that query, i.e., "UPCA", "GROCERY_ITEM", "STORE_ID", and "PRICE"

> **Observe**: The ":{UPCA}" is called the column reference notation. The colon `:` sign indicates the default prefix label, such that Ontop will generate an IRI using the default prefix and the value from "UCPA" column. There will be a case where the colon sign is not being used, such that Ontop will use the value from the column directly.

> **Observe**: The "a" is a short form of "rdf:type" used for class declaration.

> **Observe**: Ontop requires all entity names (i.e., from Classes, Properties, and Individuals) be present in the input ontology. Otherwise, it will complain as value missing and you won't be able to save the mapping.

## STEP 5 - Creating Data Property Mapping

Next, we are going to add data properties to the previous mapping. Do a double-click to the mapping item and add this new extra text in the "Target (Triples Template)" parameter:
```
:{UPCA} a :WalkersShortbreadItem ; :productName {GROCERY_ITEM} ; :price {PRICE}
```

> **Observe**: The ":productName" and ":price" are the data properties in our grocery ontology. The "{GROCERY_ITEM}" and "{PRICE}" are the column names in our database. Notice the colon `:` symbol indicating the default prefix label and the enclosing curly braces `{...}` indicating the column names.

> **Observe**: Use a semi-colon `;` to separate between mapping types.

## STEP 6 - Creating Object Property Mapping

And finally, we are going to add an object property to the same mapping by adding another extra text in the "Target (Triples Template)" parameter:
```
:{UPCA} a :WalkersShortbreadItem ; :productName {GROCERY_ITEM} ; :price {PRICE} ; :isSoldByStore :{STORE_ID} . 
```

> **Observe**: The ":isSoldByStore" is the object property in our grocery ontology. The "{STORE_ID}" is the column name in our database. Notice the colon `:` symbols in both property name and column name.

> **Observe**: You might now see the pattern in the mapping language, such that entity names must always be accompanied by a prefix label. The value for data property is always a literal so the mapping uses a direct use of the column name (i.e., no colon in the column reference). In contrast, the value for object property is always an IRI so the mapping requires a prefix label in its column reference notation.

> **Observe**: Use a period sign `.` to end the mapping.

## STEP 7 - Write Queries to Test the Mappings

Open the Query tab by selecting **Window > Tabs > Ontop SPARQL**.

Type this sample query below and select **Execute** to run the query execution.
```
PREFIX : <http://protege.stanford.edu/ontologies/grocery-ontology/>
SELECT * WHERE {
   ?x a :WalkersShortbreadItem.
}
```

> **Observe**: If you get an error message saying "Quest must be started before using this feature" then it means you need to activate the reasoner first. Go to **Reasoner > Ontop 1.18.0** and then select **Reasoner > Start reasoner**.

You should get these following results:
```
<http://protege.stanford.edu/ontologies/grocery-ontology/346-88-3329>	
<http://protege.stanford.edu/ontologies/grocery-ontology/884-64-2537>	
<http://protege.stanford.edu/ontologies/grocery-ontology/318-79-4626>	
<http://protege.stanford.edu/ontologies/grocery-ontology/831-94-2390>	
<http://protege.stanford.edu/ontologies/grocery-ontology/909-85-9836>	
<http://protege.stanford.edu/ontologies/grocery-ontology/932-32-0897>	
<http://protege.stanford.edu/ontologies/grocery-ontology/692-73-2197>	
<http://protege.stanford.edu/ontologies/grocery-ontology/996-63-0993>
```

> **Observe**: The returned string are in IRI as the result of adding the colon `:` in the mapping definition. Notice the default prefix for the default prefix label `:` is `http://protege.stanford.edu/ontologies/grocery-ontology/` (see the PREFIX definition in the query text).

Let's ask for some properties in the query and look at the returned results. You should get all the information about Walker's Shortbread following our single mapping definition.
```
PREFIX : <http://protege.stanford.edu/ontologies/grocery-ontology/>
SELECT * WHERE {
   ?x a :WalkersShortbreadItem;
      :productName ?productName;
      :price ?price;
      :isSoldByStore ?store .
}
```

## STEP 8 - Write More Mappings

At this point, you might get an intuition about creating mappings in Ontop. To speed up things around, reopen the grocery ontology but this time make sure the Ontop mappings (posc-groceries.obda) and Query examples (posc-groceries.q) files are stored at the same location as the ontology file. Ontop will automatically load these files and you should see more mappings are presented there (i.e., total of 12 mappings).

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/grocery-ontop-mappings.png" width="700"/>

Feel free to have a pause here to learn those new mappings.

## STEP 9 - Write More Queries

Go to "Ontop SPARQL" tab and you should see 5 example queries. Run each one of them and feel free to study each query.

> **Observe**: Look at "Example-03" query where it asks to show all grocery items. Notice that our mappings do not have a class declaration about GroceryItem. But our ontology says that all product items (e.g., Walker's Shortbread, Fudge Mint Cookies, and so on) are subclasses of GroceryItem and Ontop incorporates this knowledge to answer the query precisely. This is one of the key features that Ontop uses a reasoner for answering queries.

## Conclusion

Ontop provides a non-intrusive solution for businesses that would like to add a semantic layer into their existing data storage. The solution is more cost-effective for the early adopters in triplestore with better knowledge in SQL databases. The concept of ontology-based data access that Ontop is bringing is one of the best solutions for data integration. 

## Sample Prototype

The EU Optique project is one big user that uses Ontop (or ontology-based data access in general) to create a semantic data integration platform. You can access the demo here: http://optique-northwind.fluidops.net/ and login with username `demo` and password `demo`.

The demo application has a very limited access but you could try their Visual SPARQL tool at "VQS" menu item. Use the default settings and load the interface.

## Help and Support

Ontop is an open source project managed by the Knowledge Representation and Database ([KRDB Research Centre](http://www.inf.unibz.it/krdb/)) in Italy.

If you have questions about Ontop and Ontology-based Data Access, please address to https://groups.google.com/d/forum/ontop4obda

Official website: http://ontop.inf.unibz.it/


