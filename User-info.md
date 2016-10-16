# Gym Manager System

For using “_GymManager System_” you should perform the following steps:

1.  Install “**Microsoft SQL Server 2014 Express**” and “**Microsoft Server 2014 Management Studio**” or latest version (SQL Server 2016) : https://www.microsoft.com/en-us/download/details.aspx?id=52679. Open it and connect to server with “Windows authentication” or “SQL Server authentication”. 

1.  Open folder **“GymManager.DataBase”**. Open files **_“Create.sql”, “Insert.sql”, “View.sql”_** and _**“StoredProc.sql”**_. Execute these files in the order:**_ “Create.sql” ,“Insert.sql” , “View.sql” ,“ StoredProc.sql”_**) in “Microsoft Server Management Studio” (**press F5**). 

1. Open folder GymManager.Install open “Gym Manager.exe” (x64/x86), install project “GymManager” , open folder “C:\Program Files (x86)\Gym Manager”(default) and open “**_GymManager.exe.config_**”. You shoul change 

  **`<add name="GymManager" connectionString="Data Source=LEX_PC\LEX_SERVER; Initial Catalog=GymManager; Integrated Security=True" />`**
 to:

   **`<add name="GymManager" connectionString="Data Source={Your Server Name}; Initial Catalog=GymManager; Integrated Security=True" />`**

1. Open “_Gym Manager.exe_”

	In login and password text boxes typе:

*       Login: admin ; password:1111
* 	Login: adm ; password:1111
* 	Login: gym ; password:1111
* 	Login: adgym ; password:1111

Done.
