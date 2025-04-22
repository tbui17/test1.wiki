<table>
<tr>
    <th style="font-weight: bold">Name</th>
    <th style="font-weight: bold">HelpText</th>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">load</div>
        <div style="font-weight: bold">ld</div>
    </td>
    <td>
        <p>loads a data file.  Supported formats are csv, tsv, json, parquet and text.<br/>The table name defaults to the file name.<br/>If the path is not rooted, the file is searched for in path set by kusto.datapath<br/>If the table already exists, it will not be reloaded unless the -f option is used.<br/>When loading text files, a single column named 'Line' is created.<br/>Examples:<br/> .load c:\temp\data.csv        <br/> .load d.parquet data2</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">save</div>
        <div style="font-weight: bold">sv</div>
    </td>
    <td>
        <p>save results to file.<br/>Supported formats are csv,tsv,parquet.json,text<br/>If the path is not rooted, the file is stored in kusto.datapath<br/>If the name of the result is not specified, the most recent result is saved.<br/>Examples:<br/>  .save c:\temp\data.csv #saves the most recent result to a csv file<br/>  .save d.parquet abc    #saves a named result called 'abc' to a parquet file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">set</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>sets a value in the settings table<br/>Settings are used to control the behavior of the engine and can be used as internal variables<br/>Use the .settings command to show the current value of all settings<br/>Use the .knownsettings command to show the list of 'engine' settings<br/>Examples:<br/>  .set csv.separator ;   #Tell csv loader to use semi-colon separated columns<br/>  .set col LongName      #Allow queries to reference 'LongName' using $col</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">settings</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>shows all entries in the settings table</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">knownsettings</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>lists all setting definitions known to the engine<br/>Examples:<br/>  .knownsettings         #show all known settings<br/>  .knownsettings csv     #show known settings that related to csv processing</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">push</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>names and stores the previous result so that it can be used later without rerunning the query<br/>Examples:<br/>  .push result1<br/>  ... run some other queries....<br/>  .save data.csv result1  #save the earlier result to a file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pull</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>retrieves a stored result and displays it</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">results</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>shows the list of stored results</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">addtable</div>
        <div style="font-weight: bold">csvdata</div>
    </td>
    <td>
        <p>loads data from formatted inline text and adds a table<br/>The first line is assumed to be the header row.  Separators are inferred from<br/>the first row and items are trimmed by default<br/>Examples:<br/>  .addtable ages<br/>  Name   | Age<br/>  Alice  | 30<br/>  Bob    | 28<br/><br/>The table name is optional and defaults to 'data' if not provided.</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">listtables</div>
        <div style="font-weight: bold">ls,alltables,at</div>
    </td>
    <td>
        <p>Lists all available tables</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">materialize</div>
        <div style="font-weight: bold">materialise,mat</div>
    </td>
    <td>
        <p>saves a result back into the context as a table<br/>Examples:<br/>  .materialize t                # materializes the last result as a table called 't'<br/>  .materialize t storedResult   # materializes a stored result as a table called 't'</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">synonym</div>
        <div style="font-weight: bold">syn,alias</div>
    </td>
    <td>
        <p>Allows a table to be referred to using an alternate name<br/>Examples:<br/>   .synonym ['awkward table name']  t   #allows the awkward table to be referred to as 't'</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">fileFormats</div>
        <div style="font-weight: bold">fmts</div>
    </td>
    <td>
        <p>list supported file formats for save/load</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">appinsights</div>
        <div style="font-weight: bold">ai</div>
    </td>
    <td>
        <p>Runs a query against application insights<br/>The resourceId is the full resourceId of the application insights instance which can be obtained<br/>from the JSON View of the Insights resource in the Azure portal.<br/>The timespan is a duration string which can be in the format of '7d', '30d', '1h' etc.<br/>If not specified, the default is 24 hours.<br/><br/>Examples:<br/> .set appservice /subscriptions/12a.... <br/> .appinsights $appservice 7d<br/> traces | where message contains 'error'<br/><br/> .appinsights $appservice 30d<br/> exceptions<br/> | summarize count() by outerMessage<br/> | render piechart</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">startreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>starts building a report<br/>Currently only the pptx format is supported<br/>The template argument must point to a valid pptx file which will be used as a template<br/>Examples:<br/>  .startreport pptx c:\reports\weeklytemplate.pptx<br/>  .addtoreport text *name-of-title-element* "my report"<br/>  .addtoreport image *name-of-image-element* storedresult1<br/>  .finishreport c:\reports\thisweek.pptx</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">addtoreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>add results to the active report<br/>- Type must be one of image,table, text, or literal<br/>- Element must be the name of an element in the template file.  If the element<br/>  is not found, a new element may be added at the end of the report<br/>- ResultName is the name of a stored result, '_' to indicate the most recent result, or<br/>  left blank to use a result of the same name as the template element.<br/>- For elements of type 'text', only cell (0,0) is used to generate the text.   <br/>- Type 'literal' is the same as 'text' except that the ResultName is treated as a literal string.<br/>Examples:<br/>  .addtoreport image chart1 exceptionResult<br/>  .addtoreport literal title "this is the title of my report"</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">finishreport</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>finish a report by saving it out as a file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">echo</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>writes the supplied text to the output window.  This can be useful when executing a series of<br/>long-running operations.<br/><br/>Examples:<br/>  echo "starting long-running query"</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pivotColumnsToRows</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>pivots columns into rows<br/><br/>The pivotColumnsToRows command is useful for transforming data that has multiple columns<br/>that would be better expressed as a single column with a type value.<br/>For example, this table<br/>   Year | Sea | Land | Air<br/>   2020 | 100 | 200  | 300<br/>    <br/>might be better expressed as<br/>   Year | Mode | Distance<br/>   2020 | Sea  | 100<br/>   2020 | Land | 200<br/>   2020 | Air  | 300<br/><br/>.pivotColumnsToRows --Columns  Sea Land Air --ValuesInto Distance --ColumnNamesInto Mode</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">pivotRowsToColumns</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>pivots values in a column into new column names<br/><br/>The pivotRowsToColumns command is useful for transforming data that is split across<br/>multiple rows into a single row.<br/>For example, this table<br/>   Year | Mode | Distance<br/>   2020 | Sea  | 100<br/>   2020 | Land | 200<br/>   2020 | Air  | 300<br/><br/>can be collapsed into<br/><br/>   Year | Sea | Land | Air<br/>   2020 | 100 | 200  | 300<br/>    <br/>using pivotRowsToColumns --as --columnsFrom Mode --valueFrom Distance<br/><br/>Usage:<br/> .pivotRowsToColumns [result-name] --as new_table_name --columnsFrom Mode --ValueFrom Distance</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">setscalar</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Sets the value in cell 0,0 of the named result as a value in the settings table<br/>Examples:<br/>print format_datetime(now(),'yyyy-MM-dd')<br/>.setscalar file<br/>.save $(file).csv earlier_result</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">loadexcel</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>loads multiple tables from an excel spreadsheet.<br/>Tables are named after the worksheet that contains them, with an optional prefix.</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">render</div>
        <div style="font-weight: bold">ren</div>
    </td>
    <td>
        <p>render last results as html and opens with browser</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">exit</div>
        <div style="font-weight: bold">quit</div>
    </td>
    <td>
        <p>Exit application</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">display</div>
        <div style="font-weight: bold">d</div>
    </td>
    <td>
        <p>change the output format</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">run</div>
        <div style="font-weight: bold">script,r</div>
    </td>
    <td>
        <p>run a script</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">savequery</div>
        <div style="font-weight: bold">sq</div>
    </td>
    <td>
        <p>save the previous query to a file so you can reuse it</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">query</div>
        <div style="font-weight: bold">q</div>
    </td>
    <td>
        <p>run a multi-line query from a file</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">define</div>
        <div style="font-weight: bold">def</div>
    </td>
    <td>
        <p>Defines a Macro</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">macro</div>
        <div style="font-weight: bold">m</div>
    </td>
    <td>
        <p>runs a macro</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">sleep</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Sleep for a number of seconds (default is 1)<br/>Primarily used for testing but could be used for a basic slide-show</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">copilot</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>start/run copilot</p>
    </td>
</tr>
<tr> 
    <td style="display: flex; flex-direction: column; align-items: center; align-content: center; justify-items:center; justify-content: center; border-bottom: none; border-left: none; border-right: none;">
        <div style="font-weight: bold">help</div>
        <div style="font-weight: bold"></div>
    </td>
    <td>
        <p>Shows a list of available commands or help for a specific command<br/>.help            for a summary of all commands<br/>.help *command*  for details of a specific command</p>
    </td>
</tr>
</table>
