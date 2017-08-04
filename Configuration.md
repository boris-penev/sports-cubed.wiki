You must create `configure.php` file in the directory `includes/`.

You must import the initial database tables to your database:

https://gist.github.com/boris-penev/381c5196aea0132263cf

If you want to use table prefixes (for shared databases),  
you can manually edit the contents of the MySQL dump (using replace)  
or you can use the SQL Rename Table statement.

This is a sample configuration:

https://gist.github.com/boris-penev/291fe7db503e12cf60cc

After you configure sports cubed and check that the server has read permission  
for its files and execute permissions for the directories and read/write/execute  
permissions to DIR_WS_DATABASE, you should run `parser.php`.  
You can setup a cron/anacron job to execute the file periodically.

For the front-end, you must download the binaries archive sports-cubed-binary-ext  
with images and external libraries - the files of the project that are not in  
the source control. Extract them in the same directory like the source files,  
for example, the root directory should contain includes, img and js directories:

https://github.com/boris-penev/sports-cubed/releases
