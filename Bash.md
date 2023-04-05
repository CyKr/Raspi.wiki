### Arg parsing template:
```
#usage() { echo "<description>"; echo "Usage: ${basename $0} <option>;echo ""; echo "-h print this help message" }

# the below usage function will grep the comments in the getopts block below and print them
usage() { echo "$0 usage:" && grep "[[:space:]].)\ #" $0 | sed 's/#//' | sed -r 's/([a-z])\)/-\1/'; }

[ $# -eq 0 ] && usage

while getopts d:hu OPTION;
do
	case $OPTION in
	d) # This comment will be printed by the above usage function
		DISPLAY=$OPTARG
		;;
	u) # Enable SwUpdate
		swupdate=1
		;;
	h) # Print this help message
		usage
		exit 0
		;;
	*)
		usage
		exit 1
		;;
	esac
done

. formatted_echo.sh
if [[ $EUID != 0 ]] ; then
	echo_error "This script must be run with super-user privileges"
	exit 1
fi
```
- `OPTARG` - is set to current argument value
- `h` check for -h without parameters
- `h:` with parameter

### Formatted output template:
- Include the following script in another script via: `. /path/to/script.sh`.  
- Now run eg: `echo_success "Installed yocto image successfully to internal storage"`
```
#!/bin/bash

DEBUG=false
TIMESTAMP_ENABLE=false

RED="\e[31m"
YELLOW="\e[33m"
WHITE="\e[97m"
GREEN="\e[32m"
DEFAULT="\e[39m"

UNDERLINED="\e[4m"
BOLD="\e[1m"

function get_timestamp() {
  [ ${TIMESTAMP_ENABLE} == true ] && date "+%Y-%m-%d %H:%M:%S "
}

function echo_error() {
	echo -e "$(get_timestamp)${RED}[ERROR]: ${@}${DEFAULT}" >&2
}

function echo_warning() {
	echo -e "$(get_timestamp)${YELLOW}[WARN]: ${@}${DEFAULT}"
}

function echo_info() {
	echo -e "$(get_timestamp)${WHITE}[INFO]: ${@}${DEFAULT}"
}

function echo_debug() {
	[ "$DEBUG" == true ] && echo -e "$(get_timestamp)${DEFAULT}[DEBUG]: ${@}${DEFAULT}" || true
}

function echo_success() {
	echo -e "$(get_timestamp)${GREEN}[INFO]: ${@}${DEFAULT}"
}
```
### logpipe instead of echo | tee file.txt
```
#!/bin/bash
scriptname=$(basename $0)
echoerror() {
	echo $1
	echo $1 > stderr
}
# Define our logging file and pipe paths
LOGFILE="./${ echo $(basename $0) | sed s/.sh/.log/g )"
LOGPIPE="./$( echo $(basename $0) | sed s/.sh/.logpipe/g )"
# Ensure no residual pipe exists
rm "$LOGPIPE" 2>/dev/null

# Create our logging pipe
# On FreeBSD we have to use mkfifo instead of mknod
if ! (mknod "$LOGPIPE" p >/dev/null 2>&1 || mkfifo "$LOGPIPE" >/dev/null 2>&1); then
    echoerror "Failed to create the named pipe required to log"
    exit 1
fi

# What ever is written to the logpipe gets written to the logfile
tee < "$LOGPIPE" "$LOGFILE" &

# Close STDOUT, reopen it directing it to the logpipe
exec 1>&-
exec 1>"$LOGPIPE"
# Close STDERR, reopen it directing it to the logpipe
exec 2>&-
exec 2>"$LOGPIPE"



ls ./
read -p "Enter to exit"

```
### getopt as an alternative to getopts
```
#!/bin/bash

# filename: commandLine.sh
# author: @theBuzzyCoder

showHelp() {
# `cat << EOF` This means that cat should stop reading when EOF is detected
cat << EOF  
Usage: ./installer -v <espo-version> [-hrV]
Install Pre-requisites for EspoCRM with docker in Development mode

-h, -help,          --help                  Display help

-v, -espo-version,  --espo-version          Set and Download specific version of EspoCRM

-r, -rebuild,       --rebuild               Rebuild php vendor directory using composer and compiled css using grunt

-V, -verbose,       --verbose               Run script in verbose mode. Will print out each step of execution.

EOF
# EOF is found above and hence cat command stops reading. This is equivalent to echo but much neater when printing out.
}


export version=0
export verbose=0
export rebuilt=0

# $@ is all command line parameters passed to the script.
# -o is for short options like -v
# -l is for long options with double dash like --version
# the comma separates different long options
# -a is for long options with single dash like -version
options=$(getopt -l "help,version:,verbose,rebuild,dryrun" -o "hv:Vrd" -a -- "$@")

# set --:
# If no arguments follow this option, then the positional parameters are unset. Otherwise, the positional parameters 
# are set to the arguments, even if some of them begin with a ‘-’.
eval set -- "$options"

while true
do
case "$1" in
-h|--help) 
    showHelp
    exit 0
    ;;
-v|--version) 
    shift
    export version="$1"
    ;;
-V|--verbose)
    export verbose=1
    set -xv  # Set xtrace and verbose mode.
    ;;
-r|--rebuild)
    export rebuild=1
    ;;
--)
    shift
    break;;
esac
shift
done
```
-    'h' is a no-value option.
-    'v:' implies that option -v has value and is a mandatory option. ':' means has a value.
-    't::' implies that option -t has value but is optional. '::' means optional.
