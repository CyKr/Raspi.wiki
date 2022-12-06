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
	[ "$DEBUG" == true ] && echo -e "$(get_timestamp)${DEFAULT}[DEBUG]: ${@}${DEFAULT}"
}

function echo_success() {
	echo -e "$(get_timestamp)${GREEN}[INFO]: ${@}${DEFAULT}"
}
```