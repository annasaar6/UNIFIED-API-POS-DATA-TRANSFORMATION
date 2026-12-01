# UNIFIED-API-POS-DATA-TRANSFORMATION

# ETL Pipeline Reflection

This assignment helped me better understand how data can be integrated from multiple sources and formats into a single unified system. I reviewed the Fake Trillionaire ECommerce API and the ETL pipeline design, which demonstrated how REST/JSON and SOAP/XML services can be consumed and transformed into a common relational model. One of the more interesting aspects was seeing how the ETL process normalizes data from different serialization formats before loading it into a database.

For the modification portion of the assignment, I updated the ETL transformation logic so that the integer sku_id values coming from both the REST and SOAP source systems were converted into strings and prefixed with "SPTBG-". I also updated the unified database model to store sku_id as a string instead of an integer.

Unfortunately, I was unable to get the Fake Trillionaire source server running correctly in my environment. Because of this issue, I could not complete all of the curl validation steps or verify the transformed values through the unified API endpoints. However, I was still able to analyze the code structure and implement the required transformation changes based on the provided instructions.

This project improved my understanding of ETL pipelines, data transformation, SOAP versus REST services, and schema design. I would like to learn more about troubleshooting distributed applications and debugging service integration issues so I can more effectively validate end-to-end data flows in future projects.

_______________________________________________________________________________________________________________________________________

PS C:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline> (Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& c:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline\.venv\Scripts\Activate.ps1)
(.venv) PS C:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline> curl -X POST http://localhost:8080/api/unified/trigger-etl
Invoke-WebRequest : A parameter cannot be found that matches parameter name 'X'.
At line:1 char:6
+ curl -X POST http://localhost:8080/api/unified/trigger-etl
+      ~~
    + CategoryInfo          : InvalidArgument: (:) [Invoke-WebRequest], ParameterBindingException
    + FullyQualifiedErrorId : NamedParameterNotFound,Microsoft.PowerShell.Commands.InvokeWebRequestC 
   ommand
 
(.venv) PS C:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline> curl http://localhost:8080/api/unified/records?source_type=items

Security Warning: Script Execution Risk
Invoke-WebRequest parses the content of the web page. Script code in the web page might be run when 
the page is parsed.
      RECOMMENDED ACTION:
      Use the -UseBasicParsing switch to avoid script code execution.

      Do you want to continue?
    
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): n
curl : Operation cancelled due to security concerns. Use -UseBasicParsing parameter for safe HTML 
parsing without script execution.
At line:1 char:1
+ curl http://localhost:8080/api/unified/records?source_type=items
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : SecurityError: (http://localhos...urce_type=items:Uri) [Invoke-WebRequ 
   est], InvalidOperationException
    + FullyQualifiedErrorId : WebCmdletIEParsingDeclined,Microsoft.PowerShell.Commands.InvokeWebRequ 
   estCommand
 
(.venv) PS C:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline> curl http://localhost:8080/api/unified/records?source_type=orders

Security Warning: Script Execution Risk
Invoke-WebRequest parses the content of the web page. Script code in the web page might be run when 
the page is parsed.
      RECOMMENDED ACTION:
      Use the -UseBasicParsing switch to avoid script code execution.

      Do you want to continue?
    
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): n
curl : Operation cancelled due to security concerns. Use -UseBasicParsing parameter for safe HTML 
parsing without script execution.
At line:1 char:1
+ curl http://localhost:8080/api/unified/records?source_type=orders
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : SecurityError: (http://localhos...rce_type=orders:Uri) [Invoke-WebRequ 
   est], InvalidOperationException
    + FullyQualifiedErrorId : WebCmdletIEParsingDeclined,Microsoft.PowerShell.Commands.InvokeWebRequ 
   estCommand
 
(.venv) PS C:\Users\vboxuser\Desktop\762-assignments\module-6-project-1\trillionaire-pos-etl-pipeline> 
