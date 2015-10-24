# TBTAF Orchestrator

## Overview 

The TBTAF Orchestrator is the brain module of the environment, coordinates the execution and communication between the rest of the modules. It offers a Facade as well for API-based communication with the external world.

## API Specification

## Init

* **Inputs:**

   1. None

* **Outputs:**

   1. None

* **Exceptions**

   1. In case that there was any initialization error, this should be reported via TBTAF Initialization Exception.

### CreateNewProject

* **Inputs:**

   1. Reference to created TBTestSuite instance.
   2. Reference to the created TBTestBed instance

* **Outputs:**

   
### ParseScript

### CreateTestBed

### CreateTestSuite

### PublishTestPlan

### PublishTestResults

### ExecuteTestSuite

### GetTests

### GetTags
