<a name="TorXakis"></a>

# TorXakis[¶](#TorXakis)

TorXakis uses a [specification](Language_Definition.md) to test a System-Under-Test (SUT) or simulate a System.

A TorXakis [specification](Language_Definition.md) contains three parts:

*   [Model](ModelDefs.md) - Composition of processes instances that models the behavior of the SUT
*   [Adapter](AdapDefs.html) - Map abstract specification on actual SUT interfaces.
*   [Connection](CnectDefs.md) - Describe external interfaces to SUT or of simulated system.

TorXakis uses the Input-Output Conformance (IOCO) theory to  
check the actual against the specified externally observable behaviour.

TorXakis is a command line tool that takes zero or more [specification](Language_Definition.md) files as input.  
![](/attachments/download/1623/CommandLineTool.jpg)  
TorXakis has many [commands](Commands.md): the command 'help' provides a short summary of all [commands](Commands.md).

A TorXakis Editor for the Eclipse IDE is provided as a plug-in. See [Eclipse](Eclipse.md).

Copyright © 2015-2016 TNO and Radboud University  
All rights reserved.