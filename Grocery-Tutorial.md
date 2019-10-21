This tutorial will give you a quick introduction of Ontop plugin. We are going to guide you step-by-step through the process of creating a mapping model that will translate a relational data to a graph data, and show you some queries that will evaluate the model. 

In this short tutorial you will learn:
* how to work with the Ontop plugin UI,
* the Ontop mapping syntax to create the Relational-to-RDF mappings that will translate relational data to RDF graph data,
* some basic SPARQL syntax to create queries.

The estimated completion time: **30-45 minutes**.

## Setup and Installation

The Ontop plugin is available through Protégé plugin auto-update, or by manually check at **File > Check for plugins...**. Select the "Ontop OBDA Protege Plugin" and proceed to the **Install** button. You might need to restart Protégé after the installation.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/protege-auto-update.png" width="500"/>

For the tutorial, you will need to download these files:
- [Standalone Grocery database (in H2 database)](https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/posc-grocery-h2.zip) -- alternative URL: https://git.io/vPjyj
- [Grocery ontology](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.owl) -- alternative URL: https://git.io/vPjSU
- [Connection configuration](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.properties) -- alternative URL: https://git.io/JeR87
- (optional: key answers) [Ontop mappings](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.obda) -- alternative URL: https://git.io/fxoIW
- (optional: key answers) [Query examples](https://raw.githubusercontent.com/protegeproject/ontop-tutorial/master/Ontop/posc-groceries.q) -- alternative URL: https://git.io/fxoIc

(Use "Save Link As..." from the right mouse click if the download doesn't happen immediately)

## Running H2 Database

Unzip the posc-grocery-h2.zip and navigate to its root directory using y terminal application. Run the database using the given executable script.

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

A browser window will appear with a welcoming page to H2 database.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/posc-grocery-h2.png" width="700"/>

Fill out the connection parameters as below and click **Connect**.
- Saved Settings: `Generic H2 (Server)`
- Driver Class: `org.h2.Driver`
- JDBC URL: `jdbc:h2:tcp://localhost/./data/posc-groceries`
- User Name: `sa`
- Password: (leave blank)

You should be able to access our simple database with its two tables: "CATALOG" and "STORE". The relationship between the two table is presented in the schema below.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/posc-groceries-db-schema.png" width="600"/>

## STEP 1 - Starting Ontop

Open the grocery ontology using Protégé by double-clicking the OWL file.

Open the Ontop tab for the first time by selecting **Window > Tabs > Ontop Mappings** at the menu bar.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/ontop-1.18.0-ui.png" width="700"/>

## STEP 2 - Installing H2 Driver

Ontop requires a database connector to be ready in Protégé. To install the connector go to **Preferences > JDBC Drivers**. Click on the **Add** button down below the list panel. Fill out the add form as follows:
- Description: `H2 Driver`
- Class name: `org.h2.Driver`
- Driver File (jar): (Select **Browse** and point to our previously H2 root directory and choose h2-1.4.191.jar)

Click **OK** to finish and you should see the "H2 Driver" in the list with status "Ready".

Close the Preferences window and return to Protégé.

## STEP 3 - Establishing the Database Connection

Go to the "Ontop Mappings" tab and select the "Datasource manager" subtab. Fill out the connection parameters similar to the previous H2 connector setup.
- Connection URL: `jdbc:h2:tcp://localhost/./data/posc-groceries`
- Database Username: `sa`
- Database Password: (leave blank)
- Driver class: `org.h2.Driver`

Click on the **Test Connection** button and make sure you get a green message saying: "Connection is OK". This message indicates that your database is now connected with the Ontop plugin.

## STEP 4 - Creating Class Assertion Mapping

In this step, we are going to create a class assertion mapping.

Still, under the "Ontop Mappings" tab, go to the "Mapping manager" subtab and click on the **Create** button. Fill out the parameters as follows:
- Mapping ID: `Biscoff  Mapping`
- Target (Triples Template):
```
:{UPCA} a :LotusBiscoffCookiesItem .
```
- Source (SQL Query):
```
select * from CATALOG where GROCERY_ITEM = 'Lotus Biscoff Cookies'
```

> **Tip**: It is better to know first your data. Typing the SQL query first and run **Test SQL Query** will give you the whole picture of your target data source. It is important that we know exactly the column name so that we could map it to the graph model properly.

> **Explanation**: The `:{UPCA}` is called the _column reference notation_. The colon `:` indicates the default prefix used to build a unique identifier.

> **Note**: The `a` letter in the "Triple Template" is a short form of `rdf:type` used for the class assertion.

## STEP 5 - Creating Data Property Assertion Mapping

In this step, we are going to create two data property assertions and append them to our previous class assertion mapping.

Open our previous mapping and modify the string to appear as follows:
```
:{UPCA} a : LotusBiscoffCookiesItem ; :productName {GROCERY_ITEM} ; :price {PRICE} .
```

> **Explanation**: The `:productName` and `:price` are the data properties from the Grocery ontology. The `{GROCERY_ITEM}` and `{PRICE}` are the column references such that each column reference will provide the values for the corresponding data property.

We can define the datatype for the product price as a decimal as following:
```
:{UPCA} a :LotusBiscoffCookiesItem ; :productName {GROCERY_ITEM} ; :price {PRICE}^^xsd:decimal .
```

Ontop supports most of the standard data types specified by the [XML Schema: Datatypes](https://www.w3.org/TR/xmlschema-2/) specification.

## STEP 6 - Creating Object Property Assertion Mapping

In this step, we are going to create an object property assertion and again append it to our previous mapping.

Open again our previous mapping and modify the string to appear as follows:
```
:{UPCA} a :LotusBiscoffCookiesItem ; :productName {GROCERY_ITEM} ; :price {PRICE}^^xsd:decimal ; :isSoldByStore :{STORE_ID} . 
```

> **Explanation**: The `:isSoldByStore` is the object property from the Grocery ontology. The `:{STORE_ID}` is the column reference that will provide the value for the object property. Notice colon character `:` that shows the final value will be a unique identifier.

## STEP 7 - Write Queries to Test the Mappings

Open the Query tab for the first time by selecting **Window > Tabs > Ontop SPARQL** at the menu bar.

Type (or copy-and-paste) this sample query below asking all instances of LotusBiscoffCookiesItem and click the **Execute** button to evaluate the query.
```
PREFIX : <http://protege.stanford.edu/ontologies/groceries/>
SELECT * WHERE {
   ?x a :LotusBiscoffCookiesItem.
}
```

If you get an error message saying "Quest must be started before using this feature" then it means the reasoner is still inactive. Go to the menu bar and select **Reasoner > Ontop 1.18.1** and then select **Reasoner > Start reasoner**.

You should get these 8 results as the following:
```
<http://protege.stanford.edu/ontologies/groceries/127-20-5192>	
<http://protege.stanford.edu/ontologies/groceries/893-01-0044>	
<http://protege.stanford.edu/ontologies/groceries/817-37-4192>	
<http://protege.stanford.edu/ontologies/groceries/746-52-9582>	
<http://protege.stanford.edu/ontologies/groceries/796-45-1480>	
<http://protege.stanford.edu/ontologies/groceries/511-98-7164>	
<http://protege.stanford.edu/ontologies/groceries/616-03-1251>	
<http://protege.stanford.edu/ontologies/groceries/262-29-2035>
```

Notice that the returned strings above are the unique identifiers for each Biscoff Cookies item. They are called IRIs and are generated from the column reference `:{UPCA}` in our Triple Template. The IRIs are simply created by appending the default prefix `http://protege.stanford.edu/ontologies/groceries/` and the UPCA column values.

Let's add more properties in the query and look at the returned results.
```
PREFIX : <http://protege.stanford.edu/ontologies/groceries/>
SELECT * WHERE {
   ?x a :LotusBiscoffCookiesItem;
      :productName ?productName;
      :price ?price;
      :isSoldByStore ?store .
}
```
All these results are coming from the Grocery database without writing any SQL query.

## STEP 8 - Make More Mappings

At this point, we hope you got the intuition of creating mappings for Ontop. To learn more examples, we have created pre-made mappings and queries that you might have downloaded initially. To get the content of these two files, place the files in the same directory as the ontology file and reopen the ontology using Protégé. The Ontop plugin will automatically load these files and you should see more mappings in the "Mapping manager" tab.

<img src="https://github.com/protegeproject/ontop-tutorial/raw/master/Ontop/grocery-ontop-mappings.png" width="700"/>

## STEP 9 - Do More Queries

Go to "Ontop SPARQL" tab and you should see 7 example queries. These query examples are prepared in an incremental way such that each query from 'Example-01' to 'Example-07' will contain a new feature of the query language. Run each one of them and play around with the language.

To learn more about the query language features, please look at the SPARQL language specification [here](https://www.w3.org/TR/sparql11-query/).

## Deploying Ontop as a Service API
Please [refer to the official documentation](https://github.com/ontop/ontop-tutorial/blob/master/endpoint/endpoint-tomcat.md) to learn how deploying Ontop on a web server.

**API Documentation**

| Attribute | Description |
| ------------- | ------------- |
| queryLn  | _string_. A constant value: `SPARQL`  |
| query  | _string_. The SPARQL query string  |
| limit_query | _integer_. The upper limit of number of results (0 = unlimited) |
| infer | _boolean_. Should the inference engine (i.e., the reasoner) be used? |

## Conclusion

Ontop provides a non-intrusive solution for businesses that would like to add a semantic layer into their existing data storage. The solution is more cost-effective for the early adopters in triplestore with better knowledge in SQL databases. The concept of ontology-based data access that Ontop is bringing is one of the best solutions for data integration. 

## Help and Support

Ontop is an open-source project managed by the Knowledge Representation and Database ([KRDB Research Centre](http://www.inf.unibz.it/krdb/)) in Italy.

If you have questions about Ontop and Ontology-based Data Access, please address to https://groups.google.com/d/forum/ontop4obda

Official website: http://ontop.inf.unibz.it/

Ontop tutorial page: https://github.com/ontop/ontop-tutorial


