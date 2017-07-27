# Binary Checks

## B.1: Verify that the release binary file name is `bayou-1.0.0.zip`

Ensure expected file name.

## B.2: Verify binary structure

Ensure that top level directory contents are as expected.

Method

    $ unzip bayou-1.0.0.zip
    $ rm bayou-1.0.0.zip
    $ find . -maxdepth 1 -name bayou-1.0.0.jar -o -name example_inputs -o -name install_dependencies_apt.sh -o -name install_dependencies_mac.sh -o -name python -o -name resources -o -name start_bayou.sh -o -name synthesize.sh | wc -l

Assert value is 8.

    $ ls | wc -l

Assert value is 8.

## B.3: Verify dependency install.

Ensure dependency scripts install required packages on both Linux and Mac.

### Linux

Method 

    sudo ./install_dependencies_apt.sh

Assert no error messages displayed.

### Mac

    sudo ./install_dependencies_mac.sh

Assert no error messages displayed.

## B.4: Verify startup.

Ensure Bayou can launch as a background process.

Method

    $ ./start_bayou &

Assert output concludes with

    ===================================
                Bayou Ready            
    ===================================

## B.5: Verify default synthesis results.

Ensure no-arg `synthesize.sh` invocation produces non-empty result.

Method

    $  ./synthesize.sh

Assert displayed result contains at least one program.

## B.6: Verify default synthesis latency

Ensure no-arg `synthesize.sh` invocation does not exceed 2.0 seconds on test bed hardware. 

Method

    $  time ./synthesize.sh

Assert `real` duration below 2.0 seconds.

## B.7: Verify example_inputs synthesis results.

Ensure each example input program `./synthesis' invocation produces non-empty result.

Method

    $  ./synthesize.sh example_inputs/TestBluetooth.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestCamera.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestDialog.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestIO.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestSpeech.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestWifi.java

Assert displayed result contains at least one program.

## B.8: Verify example_inputs synthesis results.

Ensure each example input program `./synthesis' invocation produces non-empty result.

Method

    $  ./synthesize.sh example_inputs/TestBluetooth.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestCamera.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestDialog.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestIO.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestSpeech.java

Assert displayed result contains at least one program.

    $  ./synthesize.sh example_inputs/TestWifi.java

Assert displayed result contains at least one program.

## B.9: Verify example_inputs synthesis latency

Ensure each example input program `./synthesis' invocation does not exceed 2.0 seconds on test bed hardware. 

Method

    $  time ./synthesize.sh example_inputs/TestBluetooth.java

Assert `real` duration below 2.0 seconds.

    $  time ./synthesize.sh example_inputs/TestCamera.java

Assert `real` duration below 2.0 seconds.

    $  time ./synthesize.sh example_inputs/TestDialog.java

Assert `real` duration below 2.0 seconds.

    $  time ./synthesize.sh example_inputs/TestIO.java

Assert `real` duration below 2.0 seconds.

    $  time ./synthesize.sh example_inputs/TestSpeech.java

Assert `real` duration below 2.0 seconds.

    $  time ./synthesize.sh example_inputs/TestWifi.java

Assert `real` duration below 2.0 seconds.

## B.10: Verify logs created.

Ensure Java and Python process writing to log files.

Method

    $ grep INFO ./logs/ApiSynthesisServer.log 

Assert result is non-empty.

   $ grep INFO ./logs/ast_server.log

Assert result is non-empty.

## B.11: Verify Bayou shutdown.

Ensure Bayou can be stopped.

Method

    $ fg
    ./start_bayou.sh
    $ ^C
    <output>
    $ ps aux | grep python

Assert `ast_server` Python process not running.

     $ ps aux | grep java

Assert `ApiSynthesisServer` Java process not running.

