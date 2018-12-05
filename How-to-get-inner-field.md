Please see this test [test("DSL test schema (object) inferred correctly")](https://github.com/databricks/spark-xml/blob/f3772b296d77a5a92ae4e714f3f8cb9940f1f0f9/src/test/scala/com/databricks/spark/xml/XmlSuite.scala#L570)

i make prints in test
```scala
test("DSL test schema (object) inferred correctly") {
    val results = sqlContext.read.format("xml")
      .option("rowTag", booksTag)
      .load(booksNestedObjectFile)
    results.show()
    assert(results.schema == StructType(List(
      StructField(s"${DEFAULT_ATTRIBUTE_PREFIX}id", StringType, nullable = true),
      StructField("author", StringType, nullable = true),
      StructField("description", StringType, nullable = true),
      StructField("genre", StringType, nullable = true),
      StructField("price", DoubleType, nullable = true),
      StructField("publish_dates", StructType(
        List(StructField("publish_date", StringType))), nullable = true),
      StructField("title", StringType, nullable = true))
    ))
    results.printSchema()

    results.select("publish_dates.publish_date").show()

    assert(results.collect().size === numBooks)
  }
```
In this test you will see that schema already resolve correctly
One element
```xml
<book id="bk101">
      <author>Gambardella, Matthew</author>
      <title>XML Developer's Guide</title>
      <genre>Computer</genre>
      <price>44.95</price>
      <publish_dates>
         <publish_date>2000-10-01</publish_date>
      </publish_dates>
      <description>An in-depth look at creating applications 
      with XML.</description>
   </book>
```
schema
```
root
 |-- _id: string (nullable = true)
 |-- author: string (nullable = true)
 |-- description: string (nullable = true)
 |-- genre: string (nullable = true)
 |-- price: double (nullable = true)
 |-- publish_dates: struct (nullable = true)
 |    |-- publish_date: string (nullable = true)
 |-- title: string (nullable = true)
```
`show()` wrap your inner objects 
```
+-----+--------------------+--------------------+---------------+-----+-------------+--------------------+
|  _id|              author|         description|          genre|price|publish_dates|               title|
+-----+--------------------+--------------------+---------------+-----+-------------+--------------------+
|bk101|Gambardella, Matthew|An in-depth look ...|       Computer|44.95| [2000-10-01]|XML Developer's G...|
|bk102|          Ralls, Kim|A former architec...|        Fantasy| 5.95| [2000-12-16]|       Midnight Rain|
|bk112|         Galos, Mike|Microsoft Visual ...|       Computer|49.95| [2001-04-16]|Visual Studio 7: ...|
+-----+--------------------+--------------------+---------------+-----+-------------+--------------------+
```
In spark you have 2 option
1 you can use `results.select("publish_dates.publish_date").show()` for get your element 
2 create `case class` for your struct and transform to dataset `results.as[YourCaseClass]`
```
+------------+
|publish_date|
+------------+
|  2000-10-01|
|  2000-12-16|
|  2000-11-17|
|  2001-03-10|
|  2001-09-10|
|  2000-09-02|
|  2000-11-02|
|  2000-12-06|
|  2000-11-02|
|  2000-11-02|
|  2000-12-01|
|  2001-04-16|
+------------+
```