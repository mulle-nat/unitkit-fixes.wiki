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

```
mkdir 10_unikit_tests
cd 10_unikit_tests
```
Look in the project README for how to write UnitKit tests.

## Use cmake to build test library

Create a `CMakeLists.txt` file to compile your UnitKit tests into a shared library and edit `SOURCES`
as well as `TESTNAME`:


```
cat <<EOF > CMakeLists.txt
cmake_minimum_required( VERSION 3.1)

set( TESTNAME UnitKitTests)

project( \${TESTNAME} C)

set( SOURCES
mytest.m
)

add_library( \${TESTNAME} SHARED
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

target_link_libraries( \${TESTNAME}
   \${TEST_LIBRARIES}
   \${UNITKIT_LIBRARY}
)
EOF
```


## Create a runner script

Add a runner script in your test directory, where the unitkit tests reside:
Change TESTNAME to the desired library name, which will be created:

```
cat <<EOF > runner
#! /bin/sh

MULLE_UNAME="${MULLE_UNAME:-`uname -s | tr A-Z a-z`}"
TESTNAME="UnitKitTests"

case "${MULLE_UNAME}" in
   linux)
      LD_PRELOAD="${DEPENDENCY_DIR}/lib/libmulle-testallocator.so" ukrun "${TESTNAME}.so"
   ;;

   darwin)
      DYLD_INSERT_LIBRARIES="${DEPENDENCY_DIR}/lib/libmulle-testallocator.dylib" ukrun "${TESTNAME}.dylib"
   ;;
esac
EOF
chmod 755 runner
```

And that should be it, now you can run the test with `mulle-sde test`.



