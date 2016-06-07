Windows version config have few things should be noted to prepare proper config file.
Exec discovery path an  exec healthcheck path should be added with single quotes. 

#Linux 


           exec_command = "/etc/gobetween/exec_healthcheck.sh"
           exec_command = ["/path/to/script", "arg1", "arg2"]



#Windows 


            exec_command = 'C:\scripts\exec_healthcheck.bat'
            exec_command = ['/path/to/script', "arg1", "arg2"]

