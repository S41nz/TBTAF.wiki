# TBTAF Orchestrator

## Overview 

The TBTAF Orchestrator is the brain module of the environment, coordinates the execution and communication between the rest of the modules. It offers a Facade as well for API-based communication with the external world.

## API Specification

## Init

* **Inputs:**

   1. Optional string containing the filepath of the intitialization file that specifies all the initialization parameters to launch all the TBTAF features.

* **Outputs:**

   1. None

* **Exceptions**

   1. In case that there was any initialization error, this should be reported via TBTAF Initialization Exception.
   2. If the initialization file parameter is provided and is null or non-existing, then an Invalid Argument Exception will be thrown.

### CreateNewProject

* **Inputs:**

   1. Reference to created TBTestSuite instance.
   2. Reference to the created TBTestBed instance
   3. String containing the name of the Project to be created.

* **Outputs:**
   
   1.  None

* **Exceptions**

   1. In case that any of the provided arguments are null references or empty strings for the case of the Project ID parameter, then an Invalid Argument Exception  will be thrown.
   2. If the provided Project key already exist, then a Already Existing Project Exception will be thrown.
   
   
### ParseScript

   This is just exposing the API with the same name from the [TBTAF Interpreter](https://github.com/S41nz/TBTAF/wiki/Interpreter)


### CreateTestBed

### CreateTestSuite

### PublishTestPlan

### PublishTestResults

### ExecuteTestSuite

### GetTests

### GetTags
