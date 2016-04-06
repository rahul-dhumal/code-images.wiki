### UK Post Code Validator
---
###### Please follow below steps to setup the code 
	- import PostCodeMatcher.zip into Eclipse/NetBeans/any IDE
	- set JRE level to 7 or above
	- perform a clean and build project
	- This will create PostCodeMatcher.jar inside \\dist directory
	- OR you may directly use the PostCodeMatcher.jar inside the _"/dist/"_ directory of this zip
---
##### Assumptions & project configuration
	- Application reads inputs from configuration.properties & command line arguments
	- Valid command line arguments are - **'task1'** or **'task2'** or '**task3**'
	- default configuration properties are below -
    		- inputfile=E:/import_data.csv
    		- successfile=E:/succeeded_validation.csv
    		- failedfile=E:/failed_validation.csv
	- You may change input & output file location to appropriate location on your local drive. This file can be found inside the project *@src\com\hscic\postcode\configuration\config.properties*

###### Please follow below steps to execute the code -    
Main module to run the project is **_com.hscic.postcode.bulkimport.PostCodeTaskRunner_**

##### Task1 - Running unit tests to validate predefined set of codes
To run task1, run below command on command prompt 
 >   `java -jar "<<**_FileLocation_**>>/PostCodeMatcher.jar" **task1**` 
 
 **OR** you may directly run the app from any IDE where project is set up as mentioned in the previous section above.
- This will validate predefined set of codes against the valid UK postcode patterns & print the output to console.

---    
##### Task2 - Bulk import to generate file for invalid postcodes
To run task2, run below command on 
> `java -jar "<<**_FileLocation_**>>/PostCodeMatcher.jar" **task2**`


* It will read input file as mentioned in config.properties with key as "**inputfile**"
* If you wish to pick up file from different location, kindly update this key. e.g. inputfile=/opt/postcode/files/import_data.csv
* "failed_validation.csv" will be generated at the location mentioned in the config.properties

---

##### Task3 - Bulk import to generate separate files for invalid & valid postcodes   
To run task3, run below command 
>> `java -jar "<<**_FileLocation_**>>/PostCodeMatcher.jar" **task3**`

* It will read input file as mentioned in config.properties with key as "**inputfile**"
* This will generate "**failed_validation.csv**" and "**succeeded_validation.csv**" which will contain invalid & valid postcodes respectively.

---    
##### Summary 
* Project can be exported into archive as .jar & can be used as a component to use reading/processing/segragating valid & invalid postcodes in bulk

---
##### Contact me
* Email: rahul.dhumal500@gmail.com
* Mobile: +91 9975495036

---