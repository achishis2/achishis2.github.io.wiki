http://linuxconfig.org/bash-scripting-tutorial

$ vi predefined.sh

    #!/bin/bash
    # use predefined variables to access passed arguments
    #echo arguments to the shell
    echo $1 $2 $3 ' -> echo $1 $2 $3'

    # We can also store arguments from bash command line in special array
    args=("$@")
    #echo arguments to the shell
    echo ${args[0]} ${args[1]} ${args[2]} ' -> args=("$@"); echo ${args[0]} ${args[1]} ${args[2]}'

    #use $@ to print out all arguments at once
    echo $@ ' -> echo $@'

    # use $# variable to print out
    # number of arguments passed to the bash script
    echo Number of arguments passed: $# ' -> echo Number of arguments passed: $#'

$ ./predefined.sh test pre arguments here

    test pre arguments  -> echo $1 $2 $3
    test pre arguments  -> args=("$@"); echo ${args[0]} ${args[1]} ${args[2]}
    test pre arguments here  -> echo $@
    Number of arguments passed: 4  -> echo Number of arguments passed: $#

***

$ vi bash_backticks.sh

    #!/bin/bash
    # use backticks " ` ` " to execute shell command
    echo `uname -o`
    # executing bash command without backticks
    echo uname -o

$ ./bash_backticks.sh

    $ ./bash_backticks.sh 
    GNU/Linux
    uname -o

***

$ vi while.sh

    #!/bin/bash
    while [[ $# > 0 ]]; do
        case "$1" in
            --a)
                echo $1
                echo $#
                ;;
            b)
                echo $#
                ;;
            c)
                echo $#
                ;;
        esac
        shift;
    done

$ ./while.sh --a b c

    --a
    3
    2
    1

