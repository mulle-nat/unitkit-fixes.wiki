## Setup test environment

Create a regular test environment with 

```
mulle-sde test init
```

## Add UnitKit

Add unitkit-fixes to the test project

```
cd test
mulle-sourcetree -N add \
   --nodetype '${UNITKIT_FIXES_NODETYPE:-tar}' \
   --marks 'no-all-load,no-header,no-import,no-link' \
   --url '${UNITKIT_FIXES_URL:-https://github.com/mulle-objc-ports/unitkit-fixes/archive/${MULLE_BRANCH}.tar.gz}' \
   --branch '${UNITKIT_FIXES_BRANCH:-latest}' \
   'unitkit-fixes'
```


## Create UnitKit tests

The name of the directory containing is important. Name it `UnitKitTests` or edit the following files to 
reflect the different name:

```
mkdir UnitKitTests
cd UnitKitTests
```
Look in the project README for how to write UnitKit tests.

## Use cmake to build test library

Create a `CMakeLists.txt` file to compile your UnitKit tests into a shared library and edit `SOURCES`:


```
cat <<EOF > CMakeLists.txt
cmake_minimum_required( VERSION 3.1)

project( UnitKitTests C)

set( SOURCES
mytest.m
)

add_library( UnitKitTests SHARED
\${SOURCES}
)

set( DEPENDENCY_DIR "\$ENV{DEPENDENCY_DIR}")
set( ADDICTION_DIR "\$ENV{ADDICTION_DIR}")

set( CMAKE_LIBRARY_PATH
\${DEPENDENCY_DIR}/lib
\${ADDICTION_DIR}/lib
\${CMAKE_LIBRARY_PATH}
)

set( CMAKE_FRAMEWORK_PATH
\${DEPENDENCY_DIR}/Frameworks
\${ADDICTION_DIR}/Frameworks
\${CMAKE_FRAMEWORK_PATH}
)


find_library( UNITKIT_LIBRARY NAMES UnitKit)

message( STATUS "TEST_LIBRARIES=\"\${TEST_LIBRARIES}\"")
message( STATUS "UNITKIT_LIBRARY=\"\${UNITKIT_LIBRARY}\"")

target_link_libraries( UnitKitTests
   \${TEST_LIBRARIES}
   \${UNITKIT_LIBRARY}
)
EOF
```


## Create a runner script

Add a runner script in your test directory, where the unitkit tests reside:

```
cat <<EOF > runner
#! /bin/sh

MULLE_UNAME="\${MULLE_UNAME:-\`uname -s | tr A-Z a-z\`}"
TESTNAME="UnitKitTests"

case "\${MULLE_UNAME}" in
   linux)
      LD_PRELOAD="\${DEPENDENCY_DIR}/lib/libmulle-testallocator.so" ukrun "libUnitKitTests.so"
   ;;

   darwin)
      DYLD_INSERT_LIBRARIES="\${DEPENDENCY_DIR}/lib/libmulle-testallocator.dylib" ukrun "libUnitKitTests.dylib"
   ;;
esac
EOF
chmod 755 runner
```

And that should be it, now you can run the test with `mulle-sde test`.


## Debugging

This is a little tricky, since you will have to actually debug the `ukrun` executable, which then loads the shared library containing the tests.

Look in the runner and inspect the commandline for your operating system. Assuming Linux and being in `test/UnitKitTests` you say:

```
LD_PRELOAD="../dependency/lib/libmulle-testallocator.so" \
mulle-lldb ../dependency/bin/ukrun \
(lldb) run libUnitKitTests.so
```
or with the suggested debug options:

```
MULLE_TESTALLOCATOR=1 \
MULLE_TESTALLOCATOR_TRACE=3 \
MULLE_OBJC_DEBUG_ENABLED=YES \
MULLE_OBJC_PEDANTIC_EXIT=YES \
MULLE_OBJC_EPHEMERAL_SINGLETON=YES \
MULLE_OBJC_TRACE_ENABLED=NO \
MULLE_OBJC_TRACE_LOAD=NO \
MULLE_OBJC_TRACE_METHOD_CALL=YES \
MULLE_OBJC_TRACE_INSTANCE=YES \
MULLE_OBJC_TRACE_UNIVERSE=NO \
MULLE_OBJC_WARN_ENABLED=YES \
LD_PRELOAD="../dependency/lib/libmulle-testallocator.so" \
../dependency/bin/ukrun 
(lldb) run libUnitKitTests.so
```


