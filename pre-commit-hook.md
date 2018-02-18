When committing to the project, I made a few errors that should not happen:

* Link to `article.md` pages instead of `article.html`.
* Forget to add a title.

The following script checks if any of the two errors occurred before each commit, and stop the commit process with an error message. 
Additionally it also runs all tests and stops if the commit process if a test is not successful.

Just put the following code in the `e-maxx-eng/.git/hooks/pre-commit` and give it execution permissions:


    #!/bin/bash

    # Check for .md links
    MATCHES=$(grep -E "\[.*\]\(.*\.md(#.*)?\)" src/*/*.md src/index.md)
    if [ ! -z "$MATCHES" ];
    then
        echo "Links containing .md found:"
        echo "$MATCHES"
        exit 1
    fi

    # Check for <!--?title TITEL>
    MISSING=$(grep -L "<\!--?title" src/*/*.md)
    if [ ! -z "$MISSING" ];
    then
        echo "Title missing in:"
        echo "$MISSING"
        exit 1
    fi

    # run tests
    cd test
    ./test.sh
    STATUS=$?
    if [ $STATUS -ne 0 ];
    then
        exit 1
    fi

