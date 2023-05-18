## why shell-script ?

- If we need to perform same task often or on daily basis then to avoid to do same task again n again we can prepare one shell script of that 
  task so whenever we need to perform that task we can just simply run the shell script and our whole task will be done.
- Shell script is the simple plain text file consist of multiple commands.

***

## Shebang Shell Script - How to use shebang in Shell Script

![valid_shells](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/f4d8fe67-0031-4095-bc89-f17249dac2de)

- These are the valid shebang we can use in shell script.
- If we are not using the shebang in our shell script then shell script will run on the shell as you can see the process as below
  ![process](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/273dcf64-dcf4-4847-97bf-2dbae19bca19)
- Now if we use the shebang #!/bin/bash and then run the script then we check the process it will show that our script is running on 
  /bin/bash
- So same as shell-script there is shebang for python3 is #!/bin/bash/python
- Before running the script make sure you have given the execution permission to user.

***

## What is Built-in, Keywords and Commands in Shell script
- How we can know that this is command or built in, for example uptime is a command and echo is built-in that we can know by running as below: 
   - type -a uptime
   - type -a echo
   - type -a pwd
   - type -a if
![built_in_command](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/c0b8c3d7-7ff1-4c66-bb79-2c67ffc30d85)

- Now how shell script will execute the commands?
- So when we write any command shell will check either it is shell built in command or not so if it is built in command it will execute that 
  command directly and if it is not built in command then it will check in the $PATH (It is built in path for every commands) and check in 
  all paths one by one and if finds in any path it will execute from that.
- For example, echo is a built-in command so shell will execute that command directly and while we use uptime command as it is not built-in 
  command it will check in all the path and once it find the path will execute from that path.

![command_path](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/e5b49b9a-51e1-4142-ba55-d43dbaf63068)

- So for commands which are not built in and script will go to that paths and execute then it will lower performance in terms of millisecond.
- So whenever we writes the shell script we need to use built-in if possible then we need to use the binaries.

***
## Print Hello World - Print in Different Color in Shellscipt
- If we are printing anything without "" with echo then then it will not reserve more space and if we use the content inside "" with echo 
  then it will give same space in  output which we have given inside the script.
  Example,
  - echo This is first             shell script.  -- In this when run the script in o/p it will give only one space beween first and shell
  - echo "this is first             shell script" -- In this when run the script in o/p it will give the same space as given in script
- To print the output in different color, generally we are using 3 colors green - for success, red - for failure and yellow - for warning.
- So to do that we need to use the ASCII numbers with echo and to execute \ we have used -e. We can see all the option and it's use in 
  manual by running command: 'man command_name'
  1. Red Colour: echo -e "\033[0;31m Fail message here"
  2. Green Colour: echo -e "\033[0;32m success message here"
  3. Yellow colour: echo -e "\033[0;33m Warning message here"

![color_message_with_echo](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/aa2d9edf-9886-4cab-8c5f-a38128b18872)

- 