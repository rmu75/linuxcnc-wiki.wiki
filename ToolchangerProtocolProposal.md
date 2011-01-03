WIP - being edited. Everything below requirements not yet settled except race conditon description.


For an overview of the current toolchange process, see [ToolChange.](ToolChange..html)

# Toolchanger I/O protocol - proposed redesign

## Requirements for a revised toolchanger protocol

#'''''EMC-originated abort and toolchanger fault''''':  iocontrol  should be able to reliably abort a change operation in progress (tool-change asserted). A toolchanger may at any time signal a fault which will abort the next M6. For instance, a toolchanger finding an empty pocket during a prepare operation should be able to signal a fault to iocontrol, and iocontrol act appropriately when the M6 change operation is executed.
#'''''communicate abort/fault cause ''''': let iocontrol/EMC know why toolchanger caused an fault, and why iocontrol/EMC aborted. This is for UI purposes. It would be a candidate for a #5xxx parameter, and selective display in the UI.
#'''''no race conditions between iocontrol and toolchanger''''': the protocol between iocontrol and toolchanger must be unambigous with respect to which operation is signalled, and if a change operation is aborted or complete.
#'''''consistent view of state''''': Both parties must have a consistent view of the state at any point in time with respect to aborted versus completed, and tool number and pocket
#'''''handshaked signaling an abort/fault''''':  from emc to toolchanger, and from toolchanger to emc to make sure an abort is reliably signaled in both directions, and optionally cause lock-step behaviour. Handshaking is optional and can be jumpered in HAL if not needed. 	
#'''''Backwards compatibility''''': A toolchanger ignoring the iocontrol <tt>emc-abort</tt> line and sticking to old handling will "continue to work" (subject to race condition) 

## Semantics of abort and fault

* '''''Difference between an abort and a fault''''': 
* * An '''''abort''''' is originated by EMC and will always cause immediate termination of the program, and the interpreter goes into idle mode. An abort is passed on to iocontrol with an assoicated reason code, and will terminate a tool change process under way. It is signalled to the toolchanger together with the reason code.
* * A '''''fault''''' is a notification from toolchanger to iocontrol together with a reason code.  A toolchanger may fault at any point in time. A fault indication  will  cause the next M6 to abort.

* '''''EMC-caused abort during M6 change phase''''': The result of an aborted tool change shall be: EMC aborts at the M6 line and falls into manual mode. The current tool is still considered loaded (change to new tool was not comitted). The toolchanger shall have the same tool number considered loaded as EMC. This means that the program can be restarted exactly at the M6 line with ''run-from-line'', as this will cause a re-do of the change operation.

* '''''Toolchanger may fault  iocontrol at any time''''': The fault and its reason code is signalled to iocontrol. The next tool change (M6) will fail and abort the program. 

    ; example fault behaviour:
    ; prepare tool 42
    T42
    ; toolchanger gets the prepare number and starts to prepare
    ; gcode executes
    ; the toolchanger signals fault to iocontrol
    ; gcode still executes normally
    ; change to tool 42 which should have been prepared
    M6 ; program would abort at this line because of the previous toolchanger fault

## Outline of revised Toolchanger protocol operation

=== HAL lines for iocontrolv2 -> toolchanger protocol support: ====

* '''''emc-abort''''': BIT,OUT:	signals emc-originated abort to toolchanger. 		
* '''''emc-abort-ack''''':  BIT,IN:  Acknowledge line from toolchanger for previous signal, or jumpered to abort-tool-change if not used in toolchanger.
* '''''emc-reason''''': S32,OUT : convey cause for EMC-originated abort to toolchanger. Usage: UI informational. Valid during emc-abort True.

### HAL lines for toolchanger -> iocontrolv2 protocol support:

* '''''toolchanger-fault''''': BIT,IN:		toolchanger signals  fault. This line is contionuously monitored. A fault toogles a flag in iocontrol which is reflected in the toolchanger-faulted pin.	
* '''''toolchanger-fault-ack''''': BIT,OUT: 		handshake line for above signal. will be set by iocontrol after above fault line True is recognized and deasserted when toolchanger-fault drops. Toolchanger is free to interpret the ack; reading the -ack lines assures fault has been received and acted upon.
* '''''toolchanger-reason''''': S32,IN:	convey reason code for toolchanger-originated fault to  iocontrol.  Usage: UI informational. read during  toolchanger-fault True. Negative values will cause an Axis operator display like <tt>io fault <toolchanger-reason-code></tt> .


Other:

* '''''toolchanger-faulted''''': BIT,OUT: signals toolchanger-notify line has toggled and toolchanger-reason-code was in the fault range. Next M6 will abort.
* '''''toolchanger-clear-fault''''': BIT,IN: resets TC fault condition. Deasserts toolchanger-faulted if toolchanger-notify is line False. Usage: UI - e.g. clear fault condition button.
* '''''state''''': 	debugging pin reflecting internal state

## iocontrolv2 design overview

timing diagrams - being reworked


## Reason Codes:

Use +/- for abort/fault
	
	predefined: 
	aborted by EMC
	aborted by ESTOP
	aborted explicitely by User 

	fault caused by no tool in pocket
	fault caused by invalid pocket number
	fault caused by tool changer jammed
	
	user-defined starting at XXX / -XXX

## Usage Scenarios
### Backwards compatible (fire & forget)

* jumper abort-tool-change and  abort-tool-change-ack lines in halcmd
* just connect an old-style toolchanger as you used to
### Paranoid

* connect abort-tool-change and  abort-tool-change-ack to corresponding toolchanger inputs
* connect toolchanger-notify and toolchanger-notify-ack to corresponding toolchanger outputs
* observe 2PC protocol iocontrolv2 -> toolchanger:
* *monitor tool-*-aborted lines during tool-change and tool-prepare true:
TBD

## The race condition in the current iocontrol-based toolchanger :

![tool-prepare-and-change-v1-race-condition.png]({{ site.baseurl }}/images/tool-prepare-and-change-v1-race-condition.png)

Let's assume steps 1-6 are identical. Then the operator aborts, e.g. by hitting the Escape key.

* (6) The toolchanger completes the change and asserts <tt>tool-changed</tt>
* (7) The abort causes iocontrol to deassert <tt>tool-change</tt>. The abort makes EMC think the tool load didnt complete.
* (8) The toolchanger sees the drop in the <tt>tool-change</tt> and in response deasserts <tt>tool-changed</tt>. 

Since there is no other signaling mechanism than the <tt>tool-change</tt> and <tt>tool-changed</tt> lines, the toolchanger has no way to decide wether the drop of the  <tt>tool-change</tt> line is an acknowledgement of the change, or an abort. 

