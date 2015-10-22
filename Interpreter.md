# TBTAF Interpreter

## Overview

Parse and translate the TBTAF scripts into actual commands to either enable a TBTAF service, execute a set or single test or make a query about existing test content or test execution job.

## API Specification

### ParseScript(String ScriptPath)

This method receives the path to a given TBTAFScript that requires to be parsed in order to be translated into direct TBTAF API commands from the TBTAF Orchestrator.

### SetOrchestratorReferece(Orchestrator reference)

This method will be required in order to set the reference of the Orchestrator to a given Interpreter instance. This will be required in order to have the API at hand which the real commands translated from the script will be based on.