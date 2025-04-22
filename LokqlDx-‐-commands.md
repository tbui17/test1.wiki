<table>
<tr>
    <th style="font-weight: bold">Name</th>
    <th style="font-weight: bold">HelpText</th>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">load</div>
        <div style="font-weight: bold">ld</div>
    </td>
    <td>
        <p>loads a data file.  Supported formats are csv, tsv, json, parquet and text.  
The table name defaults to the file name.  
If the path is not rooted, the file is searched for in path set by kusto.datapath  
If the table already exists, it will not be reloaded unless the -f option is used.  
When loading text files, a single column named 'Line' is created.  
Examples:  
.load c:\temp\data.csv  
.load d.parquet data2</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">save</div>
        <div style="font-weight: bold">sv</div>
    </td>
    <td>
        <p>save results to file.  
Supported formats are csv,tsv,parquet.json,text  
If the path is not rooted, the file is stored in kusto.datapath  
If the name of the result is not specified, the most recent result is saved.  
Examples:  
.save c:\temp\data.csv #saves the most recent result to a csv file  
.save d.parquet abc    #saves a named result called 'abc' to a parquet file  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">set</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>sets a value in the settings table  
Settings are used to control the behavior of the engine and can be used as internal variables  
Use the .settings command to show the current value of all settings  
Use the .knownsettings command to show the list of 'engine' settings  
Examples:  
.set csv.separator ;   #Tell csv loader to use semi-colon separated columns  
.set col LongName      #Allow queries to reference 'LongName' using $col</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">settings</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>shows all entries in the settings table</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">knownsettings</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>lists all setting definitions known to the engine  
Examples:  
.knownsettings         #show all known settings  
.knownsettings csv     #show known settings that related to csv processing</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">push</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>names and stores the previous result so that it can be used later without rerunning the query  
Examples:  
.push result1  
... run some other queries....  
.save data.csv result1  #save the earlier result to a file  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pull</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>retrieves a stored result and displays it</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">results</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>shows the list of stored results</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">addtable</div>
        <div style="font-weight: bold">csvdata</div>
    </td>
    <td>
        <p>loads data from formatted inline text and adds a table  
The first line is assumed to be the header row.  Separators are inferred from  
the first row and items are trimmed by default  
Examples:  
.addtable ages  
Name   | Age  
Alice  | 30  
Bob    | 28  
  
The table name is optional and defaults to 'data' if not provided.  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">listtables</div>
        <div style="font-weight: bold">ls,alltables,at</div>
    </td>
    <td>
        <p>Lists all available tables</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">materialize</div>
        <div style="font-weight: bold">materialise,mat</div>
    </td>
    <td>
        <p>saves a result back into the context as a table  
Examples:  
.materialize t                # materializes the last result as a table called 't'  
.materialize t storedResult   # materializes a stored result as a table called 't'  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">synonym</div>
        <div style="font-weight: bold">syn,alias</div>
    </td>
    <td>
        <p>Allows a table to be referred to using an alternate name  
Examples:  
.synonym ['awkward table name']  t   #allows the awkward table to be referred to as 't'</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">fileFormats</div>
        <div style="font-weight: bold">fmts</div>
    </td>
    <td>
        <p>list supported file formats for save/load</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">appinsights</div>
        <div style="font-weight: bold">ai</div>
    </td>
    <td>
        <p>Runs a query against application insights  
The resourceId is the full resourceId of the application insights instance which can be obtained  
from the JSON View of the Insights resource in the Azure portal.  
The timespan is a duration string which can be in the format of '7d', '30d', '1h' etc.  
If not specified, the default is 24 hours.  
  
Examples:  
.set appservice /subscriptions/12a....  
.appinsights $appservice 7d  
traces | where message contains 'error'  
  
.appinsights $appservice 30d  
exceptions  
| summarize count() by outerMessage  
| render piechart  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">startreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>starts building a report  
Currently only the pptx format is supported  
The template argument must point to a valid pptx file which will be used as a template  
Examples:  
.startreport pptx c:\reports\weeklytemplate.pptx  
.addtoreport text *name-of-title-element* "my report"  
.addtoreport image *name-of-image-element* storedresult1  
.finishreport c:\reports\thisweek.pptx  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">addtoreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>add results to the active report  
- Type must be one of image,table, text, or literal  
- Element must be the name of an element in the template file.  If the element  
is not found, a new element may be added at the end of the report  
- ResultName is the name of a stored result, '_' to indicate the most recent result, or  
left blank to use a result of the same name as the template element.  
- For elements of type 'text', only cell (0,0) is used to generate the text.  
- Type 'literal' is the same as 'text' except that the ResultName is treated as a literal string.  
Examples:  
.addtoreport image chart1 exceptionResult  
.addtoreport literal title "this is the title of my report"  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">finishreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>finish a report by saving it out as a file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">echo</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>writes the supplied text to the output window.  This can be useful when executing a series of  
long-running operations.  
  
Examples:  
echo "starting long-running query"  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pivotColumnsToRows</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>pivots columns into rows  
  
The pivotColumnsToRows command is useful for transforming data that has multiple columns  
that would be better expressed as a single column with a type value.  
For example, this table  
Year | Sea | Land | Air  
2020 | 100 | 200  | 300  
  
might be better expressed as  
Year | Mode | Distance  
2020 | Sea  | 100  
2020 | Land | 200  
2020 | Air  | 300  
  
.pivotColumnsToRows --Columns  Sea Land Air --ValuesInto Distance --ColumnNamesInto Mode  
  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pivotRowsToColumns</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>pivots values in a column into new column names  
  
The pivotRowsToColumns command is useful for transforming data that is split across  
multiple rows into a single row.  
For example, this table  
Year | Mode | Distance  
2020 | Sea  | 100  
2020 | Land | 200  
2020 | Air  | 300  
  
can be collapsed into  
  
Year | Sea | Land | Air  
2020 | 100 | 200  | 300  
  
using pivotRowsToColumns --as --columnsFrom Mode --valueFrom Distance  
  
Usage:  
.pivotRowsToColumns [result-name] --as new_table_name --columnsFrom Mode --ValueFrom Distance  
  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">setscalar</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Sets the value in cell 0,0 of the named result as a value in the settings table  
Examples:  
print format_datetime(now(),'yyyy-MM-dd')  
.setscalar file  
.save $(file).csv earlier_result  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">loadexcel</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>loads multiple tables from an excel spreadsheet.  
Tables are named after the worksheet that contains them, with an optional prefix.  
</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">render</div>
        <div style="font-weight: bold">ren</div>
    </td>
    <td>
        <p>render last results as html and opens with browser</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">exit</div>
        <div style="font-weight: bold">quit</div>
    </td>
    <td>
        <p>Exit application</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">display</div>
        <div style="font-weight: bold">d</div>
    </td>
    <td>
        <p>change the output format</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">run</div>
        <div style="font-weight: bold">script,r</div>
    </td>
    <td>
        <p>run a script</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">savequery</div>
        <div style="font-weight: bold">sq</div>
    </td>
    <td>
        <p>save the previous query to a file so you can reuse it</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">query</div>
        <div style="font-weight: bold">q</div>
    </td>
    <td>
        <p>run a multi-line query from a file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">define</div>
        <div style="font-weight: bold">def</div>
    </td>
    <td>
        <p>Defines a Macro</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">macro</div>
        <div style="font-weight: bold">m</div>
    </td>
    <td>
        <p>runs a macro</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">sleep</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Sleep for a number of seconds (default is 1)  
Primarily used for testing but could be used for a basic slide-show</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">copilot</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>start/run copilot</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">help</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Shows a list of available commands or help for a specific command  
.help            for a summary of all commands  
.help *command*  for details of a specific command</p>
    </td>
</tr>
</table>
