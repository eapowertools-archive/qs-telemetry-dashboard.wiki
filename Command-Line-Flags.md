There are 3 modes the TelemetryDashboard.exe has, and one flag that can be added to any of these.

### The three mode flags are:  
\
-initialize  
> This will import the Telemetry Dashboard app into the environment as well as create all tasks and data connections to allow the metadata fetch to run and populate the application  

\
-fetchmetadata  
> This will generate the .csv files with all the metadata needed for the Telemetry Dashboard  

\
-test  
> This will simply test the connection to the Qlik Sense Repository Service to make sure the communication is working properly  

\  
\  
### Additional Flags:  
\
-uselocalengine  
> By default, the telemetry dashboard will use the central node engine for fetching engine objects to avoid load balancing rules. If this becomes an issue, this flag will use the engine local to where the metadata fetch is run  

\
The last flag is `-debug` which can be added to any of these (enabled on -test by default) to enable debug logging.