# Bash script to run Java program

example :

```bash
#!/bin/bash

printUsage()
{
    echo "Usage : $0 [start|stop]"
    exit 0
}

if [ $# -lt 1 ]
then
    printUsage $*
fi

# Find absolute path for resource directory
SCRIPT_PATH=$(dirname ${0})
BASE_DIR=$(cd "${SCRIPT_PATH}/.."; pwd)
CONF_DIR=${BASE_DIR}/config
LIB_DIR=${BASE_DIR}/lib
BIN_DIR=${BASE_DIR}/bin

echo "Base directory : ${BASE_DIR}"
echo "Config directory" : ${CONF_DIR}
echo "Library directory" : ${LIB_DIR}
echo "Bin directory" : ${BIN_DIR}

# Find the java binary
if [ -n "${JAVA_HOME}" ]; then
  RUNNER="${JAVA_HOME}/bin/java"
else
  if [ "$(command -v java)" ]; then
    RUNNER="java"
  else
    echo "JAVA_HOME is not set" >&2
    exit 1
  fi
fi

# Run command
MAIN_CLASS_NAME="imjang57.test.MyApp"
PID_FILE_PATH="${BASE_DIR}/app.pid"
SUB_COMMAND="$1"

case ${SUB_COMMAND} in
start)
    ${RUNNER} -classpath ".:${LIB_DIR}:${CONF_DIR}" ${MAIN_CLASS_NAME}
    echo -n $! > ${PID_FILE_PATH}
    ;;
stop)
    if [ -f ${PID_FILE_PATH} ]
    then
        kill -9 $(cat ${PID_FILE_PATH})
    fi
    ;;
*)
    printUsage $*
    ;;
esac
```