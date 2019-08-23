Create a regular test environment with 

```
mulle-sde test init
```

Add unitkit-fixes to the test project

```
cd test
mulle-sourcetree -N add --nodetype '${UNITKIT_FIXES_NODETYPE:-tar}' --marks 'no-all-load,no-header,no-import,no-link' --url '${UNITKIT_FIXES_URL:-https://github.com/mulle-objc-ports/unitkit-fixes/archive/${MULLE_BRANCH}.tar.gz}' --branch '${UNITKIT_FIXES_BRANCH:-latest}' 'unitkit-fixes'
```

Add a runner script in your test directory, where the unitkit tests reside:

```
mkdir 10_unikit_tests
cd 10_unikit_tests
cat <<EOF > runner
#! /bin/sh

MULLE_UNAME="${MULLE_UNAME:-`uname -s | tr A-Z a-z`}"
TESTNAME="mytest"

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
And that should be it.


