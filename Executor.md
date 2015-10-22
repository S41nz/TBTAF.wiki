# TBTAF Executor

## Overview 

This module receives the set of tests to execute and then launches their corresponding execution and collects the corresponding results to construct a given test report.

## API Specification

### ExecuteTests

* **Inputs:**
   1. Reference of the TBTestSuite representing the set of tests that will be executed.
   2. Optional collection of URLs corresponding to the nodes on which the test execution will be distributed.
   3. Optional collection of flags that can customize the execution of such TBTestSuite.

* **Outputs:**
   1. TBTAFResult object reporting the result of the execution.

* **Exceptions:**
   1. In case of receiving null on any of their inputs, then an Invalid Argument Exception will be thrown.
   2. In case that the list contains a non-existing node then an Invalid Node Exception will be thrown.
   3. In case that the option list contains non-supported options then an Invalid Option Exception will be thrown.

### GetStatus

* **Inputs:**
   1. Reference to the TBTestSuite being executed.

* **Outputs:**
   1. Execution status object that indicates state of the execution and current progress made at the moment of call.

* **Exceptions:**
   1. If the provided TBTestSuite reference is null then an Invalid Argument Exception will be thrown.
  


