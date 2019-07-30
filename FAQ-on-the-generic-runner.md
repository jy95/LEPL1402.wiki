## Where it is located ?

Inside `$common` folder. The entrypoint file (used by [run](https://github.com/jy95/LEPL1402/wiki/Common-Code#run-file) file) is `runfile.py` 

## What does it contain ?

```
├───runfile.py         # entrypoint used by run file
├───libs               # folder that contains all used java libraries
├───fragments          # python package that contains our core modules used in runfile.py
│   └───constants.py   # python file that contains our constants
│   └───coverage.py    # python file that contains our methods to extract JaCoCo results
│   └───helper.py      # python file that contains our miscellaneous methods used everywhere
│   └───feedback.py    # python file that contains our methods to generate feedback(s)
```

## What are the used Java libraries ?

* [JUnit 4.12](https://junit.org/junit4/) ( with its dependancy [Hamcrest 1.3](http://hamcrest.org/JavaHamcrest/) )
* [JavaGrading 0-3.2 (with feedbacks)](https://github.com/GuillaumeDerval/JavaGrading)
* [JaCoCo-0.8.4 Agent and CLI](https://www.eclemma.org/jacoco/)

## What is the workflow of our runner for a task ?

1. Loads the `feedback_settings.yaml` to override default settings, if present
2. Checks the presence of prohibited instruction(s) inside student code sample(s)
3. Inserts student code sample(s) into the right templates file(s)
4. Creates a `classes` folder ( to stores `.classes` files into a single place and thus easily create a jar file later )
5. Compiles all `.java` files ( multi-level package supported )
6. Creates a `jar` file   
   Reasons ?
   * Easy to debug in Inginious or outside ( if done outside, just have to modify the `jar` manifest for the libraries path )
   * Easy to add javaagent programs ( like JaCoCo for example )
   * Easy to run 
7. Executes the `jar` file (with the `jacocoagent.jar` library if coverage needed)
8. Extracts results and give feedback(s) on Inginious