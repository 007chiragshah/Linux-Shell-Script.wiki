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

***
## System Defined Variable in Shell Script 
- To know the system variables enter command 'env' and it will display all the system define variables.
  
![system_define_variable](https://github.com/007chiragshah/Linux-Shell-Script/assets/131476637/0b2f70b6-6810-4381-b9b7-fce5408cd172)

- Created and maintained by Linux bash shell itself. This type of variable (with the exception of auto_resume and hist-chars) is defined in 
  CAPITAL LETTERS. You can configure aspects of the shell by modifying system variables such as PS1, PATH, LANG, HISTSIZE, and DISPLAY, etc.
- There are several commands available that allow you to list and set environment variables in Linux:
  1. env – The command allows you to run another program in a custom environment without modifying the current one. When used without an 
           argument it will print a list of the current environment variables.
  2. printenv – The command prints all or the specified environment variables.
  3. set – The command sets or unset shell variables. When used without an argument it will print a list of all variables including 
           environment and shell variables, and shell functions.
  4. unset – The command deletes shell and environment variables.
  5. export – The command sets environment variables.
- Below are some of the most common environment variables:
  1. USER - The current logged in user.
  2. HOME - The home directory of the current user.
  3. EDITOR - The default file editor to be used. This is the editor that will be used when you type edit in your terminal.
  4. SHELL - The path of the current user’s shell, such as bash or zsh.
  5. LOGNAME - The name of the current user.
  6. PATH - A list of directories to be searched when executing commands. When you run a command the system will search those directories in 
            this order and use the first found executable.
  7. LANG - The current locales settings.
  8. TERM - The current terminal emulation.
  9. $ - Process ID
 10. PPID - Parent Process ID
 11. UID - Current User's ID
 12. OSTYPE - Shows the type of OS
 13. SECOND - It will show how much time taken to run the shell script

***
## Take Input From User in Shell Script
- Read Basic Value from User
  1. One Variable
     #!/bin/bash
     read name     # read is the command used to read the value from the user
     echo "Hello ${name}"
  2. Two variable
     #!/bin/bash 
     read name
     read age
     echo "Hello ${name}, and your age is ${age}"

- Read With Prompt Message -- For this we are using -p
   #!/bin/bash  
   read -p "please enter your name " name
   read -p "please enter your age " age
   echo "Hello ${name}, and your age is ${age}"

- Read Secret Text With Prompt Message -- For this we have used -s
  #!/bin/bash
  read -p "please enter your password " -s password
  echo "your password is ${password}"

- If we forgot to mention the variable name after read then by default it's value will be stored in the $REPLAY variable.
  example, #!/bin/bash
           read
           echo ${REPLAY}
           Hi my name is $name.

***
## Command Line Argument in Shell Script
- Now as till now we are passing the value in the script but if i want to pass the value while running the script.
- Suppose my script name is test.sh and now i want to pass name and age variable value while running the scrip as ./test.sh chirag 27
- So how to take that value in the script?
  - This is called positional arguments, In computer science the value start with the index 0,1,2 and so on..
  - So when we run the script as: ./test.sh chirag 27 then our as mentioned above the values are as below:
     0 = ./test.sh
     1 = chirag
     2 = 27
  - Same we can verify by print this in shell script as:
    echo ${1}
    echo ${2}
    echo ${3}
- Now how to use this positional argument in script?
  - So as we are defining the values in the script itself instead of that we will stored the positions in the variable and then will give 
    the values according to that set positions.
  - Example,
    name=${1}
    age=${2}
    echo "My name is $name and my age is $age"
  - Now run the script as: ./test.sh chirag 27
    So our output will be - My name is chirag and my age is 27
  - Now take note that if your argument has space like if i want to pass my whole name chirag shah then i need to pass the argument as 
    "chirag shah" if i forgot to mention "" then it will consider it as 2 different arguments and when we run the script as: 
     ./test.sh chirag shah 27, Our o/p will be  My name is chirag and my age is shah
  - So do not forgot to use "" which argument has the space in between.

### Special variables
- There are some special variables are there in positional arguments as below:
  1. ${0} - will represent the shell script name itself.
  2. ${#} - will show us the Total number of arguments and it is a good approach for loop concepts.
  3. ${*} - In order to get all the arguments as double-quoted, we can follow this way
  4. ${@} - Values of the arguments that are passed in the program. This will be much helpful if we are not sure about the number of 
            arguments that got passed.

***
##  Assign a Command's Output to a Variable in Shell Script
- To assign the output of the command there are 2 ways
  Var=`pwd`    -- Old way to print output in variable
  var=$(pwd)   -- Preferred way to print output in variable
  echo $var

***
## How to create read only variable in Shell Script
- To make the variable read only then first define the variable and then make it readonly with readonly command as shown below
  name="chirag"
  readonly name
- After that if you change the value it will give you an error.
- Now if you want to unset the value of any variable there are 2 ways as below:
  1. name=
  2. unset name

***
## How to Convert a String to Upper and Lower Case
### Convert First Character to Upper Case in Shell Script
#!/bin/bash
string="my name is Gaurav"
echo "${string^}"  # My name is Gaurav

### Convert a String to Upper Case in Shell Script
#!/bin/bash
string="my name is Gaurav"
echo "${string^^}" # MY NAME IS GAURAV

### Convert First Character to Lower Case in Shell Script
#!/bin/bash
string="My name is Gaurav"
echo "${string,}" # my name is Gaurav

### Convert a String to Lower Case in Shell Script
#!/bin/bash
string="My name is Gaurav"
echo "${string,,}" # my name is gaurav

### Get the Length of String in Shell Script
#!/bin/bash
string="My name is Gaurav"
echo "length of string variable is ${#string}"

***
## Substring from string
### Get Substring from a String
syntax
${string:position}

### example
#!/bin/bash
string="abcgauravabcxyz"
echo "${string:0}"  # output -> abcgauravabcxyz 
echo "${string:1}"  # bcgauravabcxyz
echo "${string:4}"  # auravabcxyz

### Get Last n Character from a String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string: -3}" # xyz

### Get Substring With Specific Length From String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string:0:3}"
echo "${string:3:3}"

### Get Match from Starting in A String
- Take note that here we need to specify the correct first character as it will by default understand that its starting from a and if we mention the b instead of then it will print the whole string as it will not find b as first character

 1. #!/bin/bash
   string="abcgauravabcxyz"
    echo "${string##a*c}" # from starting, longest match
 2. #!/bin/bash
    string="abcgauravabcxyz"
    echo "${string#a*c}"  # from starting, shortest match

### Get Shortest Match from the End
- Take note that here we need to specify the correct last character as it will by default understand that its ending with z and if we mention the y instead of then it will print the whole string as it will not find y as last character

 1. #!/bin/bash 
    string="abcgauravabcxyz"
    echo ${string%b*z}  # from ending, shortest match

 2. #!/bin/bash
    string="abcgauravabcxyz"
    echo "${string%%b*z}" # from ending, longest match 

### Replace First Occurrence of Character in String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string/abc/xyz}"

### Replace All Occurrence of Character in String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string//abc/xyz}"

### Remove First Occurrence of Character in String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string/abc}"

### Remove All Occurrence of Character in String
#!/bin/bash
string="abcgauravabcxyz"
echo "${string//abc}"

***
## How to Set Default Value of a Variable
- there are 2 ways to set the default value
   1. :- = This will set the default value when parameter set with empty string or unset
   2. -  = This will set the default value only when parameter is unset
 
 1. :- 
 - Example,   
   - with unset variable - name=${name:-World}
                           echo $name          -- O/p is World
   - When variable set empty - name=""
                               name=${name:-World}
                               echo $name        -- O/P is World

 2. -
 - Example,
   - with unset variable - name=${name-World}
                           echo $name          -- O/p is World
   - When variable set empty - name=""
                               name=${name-World}
                               echo $name        -- we'll not get any output

***
## Check is Command line variable passed or not
- If we need to check that variable is set or not we can do it as below:
#!/bin/bash
name="gaurav"   #here we have set the name variable  
: ${name:?" please set variable values. "}    #: is used to check, it's do nothing just check it value is set script runs further else will 
                                              #break and out of the script
echo "i am here."          #run the script and we will get the output- I am here

#now comment the name variable and run the script again then it will gives and error that please set the variable values

- Same we can check for the positional argument as below
- #!/bin/bash
  : ${1:?" please set variable values. "} 
  echo "i am here"

- suppose script name is test.sh run the script as: ./test.sh chirag  then o/p will be i am here
- if you run the script as: ./test.sh then it will break the script and will give an error please set variable values.

***
## Arithmetic Operator - How to do arithmetic operator 
- We can do arithmetic operations in shell script in a serval way (using let command, using expr command ) but we will recommend using 
  brackets for that.
- Different ways to compute Arithmetic Operations in Bash
  1. Using Double Parenthesis
  2. Using let command
  3. using expr command

a=5    #setting value of a as 5
b=4    #setting value of b as 4
1. Using Double Parenthesis
 - Addition
   Sum=$((a+b))  
   echo "Sum = ${Sum}" # output will be 9
 
 - Subtraction
   sub=$((a-b))  
   echo "sub = ${sub}" # output will be 1
 
 - Multiplication
   mul=$((a*b))  
   echo "Multiplication = ${mul}"  # output will be 20

 - Division
   div=$((a/b))  
   echo "Division = ${div}" # output will be 1

 - Modulo
   mod=$((a%b))  
   echo "Modulo = ${mod}"  # output will be one.

 - Exponentiation
   exp=$((10**2))  
   echo "Exponent = ${exp}" # output will be 100.

2. Using let command

#!/bin/bash
 
x=10
y=3
 
let "z = $(( x * y ))"  # multiplication
echo $z
let z=$((x*y))
echo $z

let "z = $(( x / y ))"  # division
echo $z
let z=$((x/y))
echo $z

3. using expr command
#!/bin/bash
a=10
b=3

# there must be spaces before/after the operator
sum=`expr $a + $b`
echo $sum

sub=`expr $a - $b`
echo $sub

mul=`expr $a \* $b`
echo $mul

div=`expr $a / $b`
echo $div

***
## Functions in Shell script
- Shell Functions are used to specify the blocks of commands that may be repeatedly invoked at different stages of execution.
- The main advantages of using unix Shell Functions are to reuse the code and to test the code in a modular way. Means if we are not using 
  the functions and running the code and if we get any errors then we need to check code line by line 
- Instead of this if we are using the function in the code for example we divide code in 3 parts Installation, configuration and deploy so 
  we will make this 3 functions. Now if any error comes in configuration then we know that installation function runs successfully and 
  deploy function yet not run so we only need to check the configuration function and also we can comment the installation and deploy 
  function to check only configuration part.
- The purpose of the function :
  1. Don't repeat yourself.
  2. Write once, use many times.
  3. Reduce the script length.
  4. A single place to edit and troubleshoot.
  5. Easier to maintain.
  6. If you are repeating yourself, use a function.
  7. Reusable code. 
  8. Must define before use.
  9. Has parameters supports.
 10. The best practice is to put all the functions on top of the script.
- There are 3 ways of define the function:
  1. function function_name () {
         code,,,
     }
  2. function_name () {
         code,,,
     }
  3. function function_name {
         code,,,
     }
- In the code we can use any of them but recommended to use only one type in whole code instead of using all 3 types in single code.
- Once functions are define we need to call them to execute the code inside the function by simply writing its name.
- Example,  

  function Installation () {     #defining the function
       Installation code....
  }
  Installation                 #Calling the function  
- Remember to call function once the function is defined if you call the function before it defined then shell will first go to find if any 
  function like this on the above its define and if not find any function then will search in built in and if it is not find in built in it 
  will go into the path and if not find there it will declare an error that there is not command like this.
- One more thing to remember that if define function in Installation , configuration, deploy this order but if you call functions like 
  configuration, installation and deploy then the configuration function will execute first. So take care of the order while calling the 
  function.

### How to Pass Arguments to a Functions
- We can define a function that will accept parameters while calling the function. These parameters would be represented by $1, $2 and so on
- Functions can be Recursive.
- we can get the function name using FUNCNAME variable.
- Example,
  function install(){
    echo "executing ${FUNCNAME} - start"
    echo "installing ${1}"                         #passing the argument which called with function
    echo "executing ${FUNCNAME} - end"
  }
  install "nginx"                  #Calling function with argument

### How to Create Local Variable in Functions
- All variables are global by default.
- Modifying a variable in a function changes it in the whole script. This could lead to issues.
- To prevent that we need to use local command before declaring the variable inside the function it can only be used within a function.
- It makes the variable name have a visible scope restricted to that function and its children only.
- All function variables are local. This is a good programming practice.
- Example,
  packageName="nginx"           #global variable
  function install(){
     local myname="gaurav"      #defining local variable
     echo "installing ${1}"
     packageName="tomcat"        #changing the value of global variable
  }

  echo "first ${packageName}"     #will print the first value which is nginx at starting
  echo "myname = ${myname}"       #Local variable can only be used within the function so outside the function it will not give any output
  install "${packageName}"        #Will install the nginx 
  echo "second ${packageName}"    #As value is changed it will print tomcat

***
## What is $? and test command in linux
### Exit Status
- Every command returns an exit status (sometimes referred to as a return status or exit code).
- A successful command returns a 0, while an unsuccessful one returns a non-zero value that usually can be interpreted as an error code.
- Well-behaved UNIX commands, programs, and utilities return a 0 exit code upon successful completion, though there are some exceptions.
- When a script ends with an exit that has no parameter, the exit status of the script is the exit status of the last command executed in 
  the script (previous to the exit).
- Example,
  1. echo "Learning-Ocean"
  O/P - Learning-Ocean
- Now run, echo $?
      o/p is 0  #getting exit status is zero means last command executed successfully. 
   
   2. asdasd
   o/p - asdasd: command not found
- Now run, echo $?
    o/p - 127 # getting exit status as non zero means last command not executed successfully.

### Test Command
- A test command is a command that is used to test the validity of a command.
- It checks whether the command/expression is true or false.
- It is used to check a number, string and file expression
- It is used to check the type of file and the permissions related to a file.
- Test command returns 0 as a successful exit status if the command/expression is true, and returns 1 if the command/expression is false.
- Test is used by virtually every shell script written. It may not seem that way, because test is not often called directly. test is more 
  frequently called as [. [ is a symbolic link to test, just to make shell programs more readable. It is also normally a shell builtin.
- Example,
  a=5 # assign a value(5) to variable a.
  test $a -eq 5 # checking that a = 5 or not
  echo $?
  o/p is - 0 # in last command our expression is true so its return a successful status means zero.
- Now check, test $a -eq 4
  echo $?
  o/p is - 1 #above express is not true so return non zero (1) exit status

***
## How to Use If With Command
- This block will process if the exit status of COMMAND is zero(or a command executed successfully).
- Syntax,
  if COMMAND
  then
     if Block
     Your code here.
  fi

### How to Use If With [ (Square brackets)-Integer Comparison
- We can use IF with the test command.
- instead of test command, we can use its alias that is [.
- There are few expression we can use with test
  1. eq use for equals operations.
  2. lt is used for less than.
  3. gt is used for greater then
  4. le is used for less than or equal.
  5. ge is used for greater than or equal.
  6. ne is used for not equal.
- Examples,
  1. if [ $number -eq 5 ]
  2. if [ $number -lt 5 ]
  3. if [ $number -gt 5 ]
  4. if [ $number -le 5 ]
  5. if [ $number -ge 5 ]
  6. if [ $number -ne 5 ]

### [ vs [[ in Shellscript and String Comparison
- Difference between [ and [[
  - [ is the same as the test builtin and works like the test binary (man test)
  - works about the same as [ in all the other sh-based shells in many UNIX-like environments
  - only supports a single condition. Multiple tests with the bash && and || operators must be in separate brackets.
  - Doesn't natively support a 'not' operator. To invert a condition, use a ! outside the first bracket to use the shell's facility for 
    inverting command return values.
  - == and != are literal string comparisons
  - [[ is a bash
  - is bash-specific, though other shells may have implemented similar constructs. Don't expect it in an old-school UNIX sh.
  - == and != apply bash pattern matching rules, see "Pattern Matching" in man bash
  - has a =~ regex match operator
  - allows the use of parentheses and the !, &&, and || logical operators within the brackets to combine sub-expressions


### String Comparison
- We can compare and check if string is equal or not with == sign 
- Example,
  1. if [ "learningocean" == "learningocean" ]   #true
  2. if [ learningocean == learningocean ]       #true 
  3. name=learningocean    #defining string in the variable
     if [ name == learningocean ]      #true
  4. name=learning ocean            
     if [ $name == learning ocean ]   #wrong and will get error as ./test.sh: line 2: ocean: command not found
                                                                   ./test.sh: line 3: [: learning: binary operator expected
  5. if there is a space in between your strings then need to define string in "" as below
     name="learning ocean"
     if [ "$name" == "learning ocean" ]     #True
  6. name="learning ocean"
     othername="learning ocean"
     if [ "${name}" == "${othername}" ]    #true
  7. name="learning ocean"
     othername="learning ocean"
     if [ ${name} == ${othername} ]    #False as we missed the "" in if as we have used in above if statement
  8. name="learning ocean"
     othername="learning ocean"
     if [[ ${name} == ${othername} ]]    #true- to avoid "" in if statement for variable we can use [[ ]]

### String Operation in ShellScript with [[ which is not possible with [
- if [[ -n ${name} ]]                  # -n mean string length is non zero so below condition will become true.
- if [[ -z ${name} ]]                  # -z mean string length is zero, so below condition is false.
- if [[ ${name} == ${othername} ]]     # check two string are equals using ==
- if [[ ${name} != ${othername} ]]     # check two string are not equals.

- Note we can use [[ in number conditions also


### How to Check File is Exist, Directory, Block Device, Character Device
- Suppose we want to check that file is a regular file or directory, the file have read, write or execute permission then again we have use 
  test command or ([[ or [) with if condition.
- file_full_path="/home/kali/abc.txt"

1. if [[ -d $file_full_path ]]     # check file is a directory.
2. if [[ -b $file_full_path ]]     # -b means file is block device.
3. if [[ -c $file_full_path ]]     # check, file is a char device.
4. if [[ -e $file_full_path ]]     # check, file exists.
5. if [[ -r $file_full_path ]]     # check, file have read permission.
6. if [[ -w $file_full_path ]]     # check, file have write permission
7. if [[ -x $file_full_path ]]     # check file have execute permission.

### NOT Operator
- The NOT logical operator reverses the true/false outcome of the expression that immediately follows.
- For example, if a file does not exist, then display an error on the screen.
- Example,
  name="saurav sharma"
  othername="gaurav sharma"
  if [[ ! ${othername} == ${name} ]]
- The both variables are not equal so it returns false but the not operator '!' make it true hence the if block will be execute.

### AND operator in Shell script (&&)
- The second command will only execute if the first command has executed successfully i.e, its exit status is zero. This operator can be 
  used to check if the first command has been successfully executed. This is one of the most used commands in the command line.
- syntax
  - command1 && command2
  - command2 will execute if command1 has executed successfully. This operator allows us to check the exit status of command1 and it returns 
    true only and only if all commands execute successfully.
  - Same way we can use multiple commands with && operator and next command will execute only if previous command has the exit status 0.

### OR operator in Shell script (||)
- This is logical OR. If one of the operands is true, then the condition becomes true.
- Syntax:
  - command1 || command2
  - command2 will execute only if command1 has failed.
  - If the previous command is run successfully it will not go further to check next command as OR operator needs only command to run 
    successfully to return exit status 0.
  - It returns false only and only if all commands return not zero exit code.

### If-Else In Shellscript 
- If the specified condition is not true in the if part then the else part will be executed.
- Syntax:
  if [ expression ]
  then
     statement1
  else
     statement2
  fi

### Nested If-Else In Shell script
- we can define if-else inside if-else.
- A nested if-else block can be used when one condition is satisfied then it again checks another condition.

### elif In Shellscript 
-  To use multiple conditions in one if-else block, then elif keyword is used in shell. If the expression1 is true then it executes 
   statements 1 and 2, and this process continues. If none of the conditions is true then it processes else part.
- Syntax:
   if [ expression1 ]
   then
      statement1
      statement2
      .
      .
   elif [ expression2 ]
   then
      statement3
      statement4
      .
      .
   else
      statement5
   fi

### Case in Shell Script
- You can use multiple if...elif statements to perform a multi way branch. However, this is not always the best solution, especially when 
  all of the branches depend on the value of a single variable.
- Shell supports case...esac statement which handles exactly this situation, and it does so more efficiently than repeated if...elif 
  statements.
- Syntax:
  action=${1,,}      #here ,, is used to convert argument string in small characters
  case ${action} in
    start)
        echo "going to start"
        echo "actionone two"
        ;;
  esac 

### Case Statement with Regex
- Here we can also match the character if user entered the Capital or Small so we can verify it in single line with []
- Syntax:
  read -p "enter y or n: " ANSWER
  case "$ANSWER" in
    [Yy])                           #here we are matching the characters, as we have asked user to enter y and n but if user entered the 
                                    #value in Capital instead of even though it should work,. We can use the Pipe also to match other 
                                    #character like [Yy] | [Yy][Ee][Ss])
        echo "you answer yes"
        ;;
  esac

### Pattern matching with case 
- Here what can we do is we have asked user to enter y or n but user enters yess, yessss, yeeessss, or no, noo, noooo even though it should 
  work as only starting character should be y or n. For that we will use *
  [y]*)                          
        echo "you enter Yes"
        ;;

***
## While Loop in shell script
- A while loop is a statement that iterates over a block of code till the condition specified is evaluated to true. We can use this 
  statement or loop in our program when do not know how many times the condition is going to evaluate to false before evaluating to true. 
- This repeats until the condition becomes false.
- Syntax:
  while [[ condition ]]
  do# statements# commands
  done
     OR we can use
  while [ condition ]
  do# statements# commands
  done 

### How to Read a File in Shell script
- we can read a file with the help of read and while.
- The return code of read command is zero, unless the end-of-file is encountered.
- We can read the file in 3 ways
  1. Standard Input
     file_path="/etc/passwd"
     while read line
     do
          echo "$line"
          sleep 0.20
     done < $file_path

  2. Direct Input
     cat /etc/passwd | while read line
     do
          echo "$line"
          sleep 0.20
     done
 
  3. with echo command
     echo "gaurav \n saurav" | while read line
     do
          echo "$line"
          sleep 0.20
     done

***
## Until Loop In Shell script
- The Until loop is used to iterate over a block of commands until the required condition is false.
- It is same as while loop but mirror of it
- Syntax:
  until [ condition ];
  do
     block-of-statements
  done
- Here, the flow of the above syntax will be –
  1. Checks the condition.
  2. if the condition is false, then executes the statements and goes back to step 1.
  3. If the condition is true, then the program control moves to the next command in the script.

***
## For Loop In Shell script
- The for loop moves through a specified list of values until the list is exhausted.
- Keywords are for, in, do, done
- List is a list of variables which are separated by spaces. If list is not mentioned in the for statement, then it takes the positional 
  parameter value that were passed into the shell.
- Var name is any variable assumed by the user.
- Syntax:
  #!/bin/bash
  for variableName in item1 item2 item3 item4 item5 item6
  do
      echo "${variableName}"
  done
- We can also use the file to read lines from the files.

***
## $@ and $* in ShellScript
- $@ behaves like $* 
- The difference is when quoted the "$@" and if there is space in arguments like aman chirag minal so it print word by word but if we do 
  "$*" and pass the same argument it will consider it whole line and print in the single line.


***
## Break Statement in Shell script
- It will be valid for all the loops.
- The break statement is used to terminate the execution of the entire loop, after completing the execution of all of the lines of code up 
  to the break statement. It then steps down to the code following the end of the loop.
- We can use it in single loop or multiple loop or a nested loop.
- Syntax is simple- break;
- The break command can also be used to exit from a nested loop using this format − break n (Here n specifies the nth enclosing loop to the exit from.)
- This syntax is used like when you want some value and but you don't know the sequence so you can simply run the loop will check value one 
  by one and once you got the desired value you will be out of loop.
- This we can achieve with break statement with the loop
- Break statement will break the most inner loop means the loop which above the loop in which break statement written.
- Example,
  num=100
  while [[ $num -le 1 ]]
  do
      echo $num
      if [[ $num -eq 5 ]]
      then 
          echo "We got our number now leaving the loop"
          break;
      fi
      ((num++))
  done

***
## Continue Statement
- We can use this statement when we want to skip something when the condition is true.
- The continue statement is similar to the break command, except that it causes the current iteration of the loop to exit, rather than the 
  entire loop. - continue n (Here n specifies the nth enclosing loop to continue from.)
- It's syntax is simple- continue;
- Like with the break statement, an integer argument can be given to the continue command to skip commands from nested loops.
- Example we will print the number from 1 to 10 but i do not want to print 5 so when number 5 will come i will skip it with contnue
  num=0
  while [[ $num -le 11 ]]
  do
      ((num++))
      if [[ $num -eq 5 ]]
      then 
          continue;
      fi
      echo ${num}
  done

***
## Nested Loop in Shell script
- Nested for loops means loop within loop. They are useful for when you want to repeat something several times for several things.
- We can use the break or continue statement with nested loops
- Here we can specify which level of group we want to break or continue by providing any number after statement as by default it will break or continue the most inner loop.

***
## Select Statement
- The select loop is an infinite loop that only ends when there’s a keyboard interrupt or a break statement is encountered but that’s not 
  what makes it unique or interesting.
- The select statement allows users to choose from multiple options by default and it will prompt the user for an input.
- You do not have to write any code to accept user input as the select loop is pre-built to handle it.
- Advantages:
   - This loop can be used to make menus within your script while keeping the script looping infinitely.
   - The select loop in shell scripts is that it can be combined with the switch case statements to create really interactive menus or 
     script pivots.

***
## Debug Shellscript - Exit from Shellscript when any Command Gives Error
- We can debug the script by running script as: sh -x script_name.sh
- Here -x is used to debug the script.
- Now what we want to set the debug inside the script the we can do as below
- use the 'set -x' starting of the script.
- Now it is in debug mode but what happen we got an error in between the code so we where the error is with debug but after error our script 
  is running the commands below the error line.
- But we want when we got the error we will be out of script
- then use 'set -e' starting of the script, by this we will be out of script when we got the error.
- Now it will debug the whole script but what if only want to debug some block of code then we can do as below
  set +x           #setting the debug
   Blocks of code
  set -x           #closing the debug
- And if we want to use both then we can mention the set-xe or set -ex at starting of the script.

===========================================================End of Shell Script=============================================================