# TBTAF Interpreter

## Overview

Parse and translate the TBTAF scripts into actual commands to either enable a TBTAF service, execute a set or single test or make a query about existing test content or test execution job.

## API Specification

### ParseScript

This method receives the path to a given TBTAFScript that requires to be parsed in order to be translated into direct TBTAF API commands from the TBTAF Orchestrator.

* **Inputs:** 
   1. String containing the path to a given TBTAF script.
* **Outputs:** 
   1. Result Object indicating the results of the parsing process, either reporting success, warnings and/or errors which if found, also include their corresponding locations within the script content.
* **Exceptions:** 
   1. If null or invalid locations are provided then throw an invalid argument exception.

### SetOrchestratorReference

This method will be required in order to set the reference of the Orchestrator to a given Interpreter instance. This will be required in order to have the API at hand which the real commands translated from the script will be based on.

* **Inputs:** 
   1. Reference to an instance of the TBTAF Orchestrator.
* **Outputs:** 
   None
* **Exceptions:** 
   1. If null reference is provided then throw an invalid argument exception.