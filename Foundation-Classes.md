# Overview

This section provides a description of the foundation classes used across the different modules within the TBTAF. Such classes provides both code and design reuse for:

* Test code generation
* Test code execution
* Code metadata creation and management.
* Test verdict management

# Specification

## TBTestCase

### Overview

Interface which every test case should implement in order to be executed by TBTAF.

### Methods

* setup()
* execute()
* verdict()
* cleanup()
* getResult():TBTAFResult
* getTestLog():TBTAFTrace
* getMetadata():TBMetaData
* setMetadata(TBMetaData)
* Timeout attribute

## TBTestSuite

### Overview

Classic concept of test suite. Basically a rigid collection of tests that are manually grouped under a given criteria and will get executed once that the test suite gets submitted to the Executor module

### Methods

* getSuiteResult()
* addTestCase(TBTestCase)
* getTestCases():TBTestCase[]
* getSuiteTrace():TBTAFTrace[]

## TBSmartTestSuite

## TBTAFEvent

## TBTAFResult

## TBTAFTrace

## TBMetaData