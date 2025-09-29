# Welcome to TBTAF Wiki!!

TBTAF stands for Tag Based Test Automation Framework. Which primary objective is to provide technology for smart test execution automation.

# Principles and Goals
* Both test specification and code will not longer be two separate artifacts.
* Write test code decorated with the corresponding specification to enable correct and smart execution.
* Enabling of smart regression testing. No more brute force approach.
* Unify both production and test code under the same specification in a non-intrusive way for the functionality.

# Architecture

## Overview

![Architecture Overview](https://docs.google.com/drawings/d/1kPWKdWDap36aE8ZYt1vu8GIYSwFfb-bU7EQO07yMbcQ/pub?w=960&h=720)

## TBTAF Foundations

The foundation classes involved as the base of the TBTAF can be found [here](https://github.com/S41nz/TBTAF/wiki/Foundation-Classes).

## Modules Specification

The modules involved on TBTAF are the following ones:

* [Interpreter](https://github.com/S41nz/TBTAF/wiki/Interpreter)
* [Discoverer](https://github.com/S41nz/TBTAF/wiki/Discoverer)
* [Listener](https://github.com/S41nz/TBTAF/wiki/Listener)
* [Databridge](https://github.com/S41nz/TBTAF/wiki/Databridge)
* [Executor](https://github.com/S41nz/TBTAF/wiki/Executor)
* [Orchestrator](https://github.com/S41nz/TBTAF/wiki/Orchestrator)
* [Publisher](https://github.com/S41nz/TBTAF/wiki/Publisher)

## Roadmap for 2016

* TBTAF Listener implementation
* TBTAF Databridge implementation
* Add support for SmartTestSuite for TBTAF Publisher.
* Add support for SmartTestSuite for TBTAF Executor.
* Implement TBTAF Remote agent for distributed test execution.
* Implement CLI interpreter for TBTAF execution.
* Enhance report and test plan content formats for TBTAF Publisher.
* Add support for other test reporting formats (PDF and JSON) for the TBTAF Publisher.
* Add support for execution flags for TBTAF Executor.

## Roadmap for fall 2022

* TBTAF Listener implementation
* Add support for SmartTestSuite for TBTAF Publisher.
* Add support for SmartTestSuite for TBTAF Executor.
* Implement TBTAF Remote agent for distributed test execution.
* Implement CLI interpreter for TBTAF execution.
* Add support for execution flags for TBTAF Executor.

## Roadmap for 2025-26

* Enhance the publisher module so that it can provide summary reports via GenAI (RAG enabled)
* TBTAF executor as Model Context Protocol (MCP) server
* Enhance the TBTAF discoverer to create human readable reports for test content inventory
