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
* verdict() [Optional]
* cleanup()
* getResult()
* getTestLog()
* Timeout attribute

## TBTestSuite

## TBSmartTestSuite

## TBTAFEvent

## TBTAFResult

## TBTAFTrace

## TBMetaData