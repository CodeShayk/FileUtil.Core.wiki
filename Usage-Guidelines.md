Single Line File Format
-------------


**Case 1:** Let us see how we can parse a delimiter separated file with no header and footer rows.
------------------------------------------------------------------------

 
**Note:** This file will have rows with no line head as all lines are of same type
*ie. default is type of data.*  

> For the example rows below, we can parse the file with just few lines of code and minimal configuration.
> 
    |Mr|Jack Marias|Male|London|
    |Dr|Bony Stringer|Male|New Jersey|
    |Mrs|Mary Ward|Female||
    |Mr|Robert Webb|||
> 

**Configuration**
-------------

We can configure the parser and provider setting for FileUtil to override the defaults.

The below configuration shows the complete set of attributes required to parse a delimiter separated file with no header or footer rows.

At a minimal you can specify the folder location `{"providerSettings":{ "folderPath":"C:work"}` where the source file will reside. You can override defaults as required.

By default, the file is read using the default file system provider. You can pass in your own implementation of the provider > to custom read file from desired location. We will later show how you can acheive this.


    {
        "configSettings":{
            "parserSettings": { "delimiter":{ "value":"|"} },
            "providerSettings": {
                    "folderPath":"C:work",
                    "fileNameFormat":"File*.txt",
                    "archiveUponRead":"true",
                    "archiveFolder":"Archived"
        }
    }	
}	  


 The  `"fileNameFormat":"File*.txt"` attribute (by default is empty) can
 be used to search the folder location for files with a specific name pattern.
 if not specified then all available files in the folder location will be searched.
 


**Code** 
-------------
To parse a row into a C# class, you need to implement **FileLine** abstract class.
By doing this you create a strongly typed line representation for each row in the file.

Consider the file below -
> 
    |Mr|Jack Marias|Male|London|
    |Dr|Bony Stringer|Male|New Jersey|
    |Mrs|Mary Ward|Female||
    |Mr|Robert Webb|||
> 

Let us create an employee class which will hold data for each row shown in the file above. The properties in the line class should match to the column index and data type of the fields of the row. 

We use the column attribute to specify the column index and can optionally specify a default value for the associated column should it be be empty. As a rule of thumb, the number of properties with column attributes should match the number of columns in the row else the engine will throw an exception. 

FileLine base class has an index property that holds the index of the parsed line relative to the whole file, an array of errors (should there be any column parsing failures) and type property to denote if the file is of type header, data or footer (default is data) 
 

     public class Employee : FileLine
        {
            [Column(0)]
            public string Title { get; set; }
            [Column(1)]
            public string Name { get; set; }
            [Column(2)]
            public string Sex { get; set; }
            [Column(3, "London")]
            public string Location { get; set; }
        } 

Once you have created the line class it is as simple as calling the Engine.GetFile() method as follows

>
   `var files = new Engine(configSettings).GetFiles<Employee>();`

The engine will parse the files found at the specified folder location and return a collection of 
 `File<Employee>` objects ie. one for each file parsed with an array of strongly typed lines (in this case Employee[]).

```
public class File<T> where T: FileLine
    {
        /// <summary>
        /// File meta data.
        /// </summary>
        public FileMeta FileMeta { get; set; }
        /// <summary>
        /// Strongly typed parsed lines.
        /// </summary>
        public T[] Data { get; set; }
       
    }
```

-------------