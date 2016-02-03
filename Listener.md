# TBTAF Listener

## Overview

Service that can be listening to the changes submitted to a given source code repos and send the notifications to the Orchestrator to trigger commands that may apply depending on a given criteria (triggers).

## API Specification

### AddRepoListener

* **Inputs**
* **Outputs**
* **Exceptions**

### RemoveRepoListener

* **Inputs**
   1. Reference to the RepoListener instance that was previously created and it is required to be removed from the Listener service.

* **Outputs**
   1. N/A

* **Exceptions**
   1. In case that a None is provided or a non-subscribed RepoListener instance is submitted then an Invalid Argument Exception will be thrown.

### Init

* **Inputs**
   1. An optional string containing the file path to a Listener control file that will initialize all the parameters for the Listener service once the listener instance has been launched.

* **Outputs**
   1. N/A

* **Exceptions**
   1. In case that there is a non-existent nor readable location provided as the Listener control file. An Invalid Argument Exception will be thrown.
