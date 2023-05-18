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

***
## Comments and Echo in Shell script - Multiple Line Print Statement
### Comment in shell script
- In shell script we can do comment by using '#' symbol.
- So when we have write command and then do # and write something then after # everything will be considered as comment.
- For Example, 'echo "this is shell script" #This command will print ' so when you run the script it only will print "This is shell script"
  Also remember if you put the # inside "" then it will print the '#' because with echo command everything in "" is printable.
  
  ![comment](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/a94eed59-70e7-41d3-9e05-74a2a417a4ec)

### Multiple line print
- If you want to print the output in multiple lines with echo command then you need to write that in shell script as below:
  echo "My
  name
  is
  Chirag"
- Now if you run this script the output will be print in separate line and if you use the '\' after the line then output will print in 
  single line as '\' means the line is still not completed and the below line is continuing in this line.
 
  ![multiple_line](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/9c489621-f7d6-4aae-bd05-50a38352be42)

- '\' is not used with only echo command it will same with every commands.
- Now it we use the different keys as per our use:
  - \t  == It will give the tab in between where we have used
  - \v  == It will give the vertical tab in between where we have used
  - \n  == It will give the new line from where we have used

- Kindly note that with echo we are using the "" and we can use the '' too but with single '' the issue is it will print all the value as it is. for example, if we write echo 'My \    Then it will print this output as it is. It is known as solid ''.
                              name \
                              is \
                              Chirag"

***
## User Define Variable in Shell Script - How to Define Variable
###  Why we need to define variable ?
  - Suppose we are using our name in one file and it is using let's say 15-20 times in single file now this name is getting change often so 
    when it will be changed than we need to change it each place where it used and sometime we forget to do in one place then it might 
    create some issue.
  - So to avoid that error we will define that name into one variable and we will use that variable where we want to use the name so when we 
    want to change the name we only need to change at one place which is in variable and it will affect all the places.

### How to write User Define Variables?
   
  ![variable_define](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/93f373be-5a8c-47a1-8264-e1e2572d3cd0)

  - Suppose we are printing one sentence say: echo "My name is Chirag and my age is 27."
  - Now if the name and age using multiple times then we can define the variable in staring of the script.
  -   Name="Chirag"
      Age=27
  - Precautions while defining the variable is that There should be no space before or after = sign.
  - Now when you want to print name then we use the variable in place of that name but please note that wherever you define the variable ou 
    need to use the '$' before that variable to print the value of it like if we want to use the Name variable then i have use it as '$Name' 
    otherwise we will not get the value of that variable.
  - We can define the variable in 2 ways:
    1. $Name, and 2. ${Name}
  - Both will give the same output but the only difference is if we use some words after the variable then first will not give the output 
    but second will give. For example out variable is Work and it's value is program and while printing we want to add 'ing' after variable 
    output then it we do so with first one then it will consider whole as a variable and will not print anything as we haven't mention that 
    type of variable while with 2nd method we are defining variable in {} so it will not cause any error.
  - 1st Method will also cause the issue while concatenating the variables.
  - Example, 1. $Working, and 2. ${Work}ing
  - Always prefer 2nd method to define the variable as it will be the best practice.
  - We can define the variable in single line also with space separating and also each variable in new line.
  - We are prefer to mention each variable in new line so if anyone see the script they have idea about variables.

### Rules for Naming Variable Name - Valid Variable Name in Shell Script
- Variable should be start with special character or alphabet not with the number.
- You can use the numeric value between whole name.
- Variables are case sensitive like name, Name, nAmE, nAME,etc. are different variables.
- variable name cannot be reserved words
- variable name cannot have the white space in between.
- the variable name cannot have special character

