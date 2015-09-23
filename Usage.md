# Introduction

SCHNAPS can be used as an executable or can be linked to as a library. The current documentation is about its use as an executable.

# Arguments

SCHNAPS may be called using the current formulation:

`schnaps [-d] [directory] -c config -s scenario [-p] [parameters]`
  * **-d** Change the current running directory. If specified, SCHNAPS will perform a `chdir` to the specified directory before continuing.
  * **-c** Configuration file name.
  * **-s** Scenario name. This must refer to a scenario described in the configuration file specified before.
  * **-p** A list of parameters separated by comma.

### Parameters

SCHNAPS is configurable through the use of several parameters. General use:

`parameter1=value1,parameter2=value2,...`
  * **print.log**
    * Type: Bool
  * **print.input**
    * Type: Bool
  * **print.output**
    * Type: Bool
  * **print.prefix**
    * Type: String
    * Specifies the prefix to append to outputs. It will be appended as it is so if it is used to specify a directory, it should terminate with "/" (on UNIX).
  * **threads.generator**
    * Type: UInt
    * Specifies the number of threads to use during individuals generation.
  * **threads.simulator**
    * Type: UInt
    * Specifies the number of threads to use during simulation.