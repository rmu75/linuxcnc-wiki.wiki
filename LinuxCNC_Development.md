    THIS PAGE IS BEING EDITED TO REFLECT THE AGREEMENT TO REBRAND EMC2 TO LINUXCNC

----

## Improvements

* Thoughts about a future [ToolChangerImplementation](ToolChangerImplementation.html)
* Some [AdditionalGCodeFunctionality](AdditionalGCodeFunctionality.html) , might be done as a different interpreter for EMC2
* Adding a configuration program based on [EmcConfig](EmcConfig.html)
* Thoughts on [MessagingLayer](MessagingLayer.html)
* Thoughts on [G0_Feedrates](G0_Feedrates.html) and [G0_Feedrate_Override](G0_Feedrate_Override.html) 
* Thoughts on [SynchronizedOutputs](SynchronizedOutputs.html)
* [G-Wiz](G-Wiz.html): A Conversational GCode Generator
* customizable HAL control panels with [pyVCP](pyVCP.html) (also integrates with AXIS)
* customizable, EMC2 specific text [highlighting_in_gedit](highlighting_in_gedit.html)
* blah blah blah blah [highlighting_in_vim](highlighting_in_vim.html)
* [Introspection](Introspection.html) - the ability for g-code to access EMC2's state (in #variables)
* [Advanced_Configuration](Advanced_Configuration.html) - advconf - Advanced configuration Wizard (based on stepconf)

## Interpreter changes

* [Named Parameters](Named_Parameters.html) A Proposal by Lerman
* [AlternativeNamedParameterSyntax](AlternativeNamedParameterSyntax.html) the sequel
* [PythonBindings](PythonBindings.html) provide a python shell to access emc's canonical interface and rs274 interp

## Get-together's
# Fest 2005
## [Code_Base_Queries](Code_Base_Queries.html) (this was before the [CodeFest](CodeFest.html) 2005, can be treated as a [ToDo](ToDo.html) ToDiscuss list)
## [TopicsForDeveloperDiscussionAt_EMC_Fest_2005](TopicsForDeveloperDiscussionAt_EMC_Fest_2005.html) (this was before the [CodeFest](CodeFest.html) 2005)
## [ProgrammerDecisions_Fest_2005](ProgrammerDecisions_Fest_2005.html) (decisions after the Fest)
# Fest 2006 
## [EMC_Fest_2006](EMC_Fest_2006.html)
# Fest 2007 
## [EMC_Fest_2007](EMC_Fest_2007.html)
# Future get-together's
## [EMC_Fest_2008](EMC_Fest_2008.html)
## [FirstEuCodeFest](FirstEuCodeFest.html) - period indeterminate

## Current development useful docs

* [Simple_Tp_Notes](Simple_Tp_Notes.html) - how the trajectory planner works
* If you want to touch NML parts, have a look at adding a [CustomNMLMessage](CustomNMLMessage.html)
* building an [StandAloneInterpreter](StandAloneInterpreter.html)
* using different [Interfaces](Interfaces.html)
* [http://www.linuxcnc.org/EMC2_Code_Notes.pdf](http://www.linuxcnc.org/EMC2_Code_Notes.pdf) is a little dated, but still has some good info. <- dead
* [http://www.linuxcnc.org/docs/EMC2_Developer_Manual.pdf](http://www.linuxcnc.org/docs/EMC2_Developer_Manual.pdf) explains coding conventions and a general overview of emc's internals
* [Terminology_Definitions](Terminology_Definitions.html)
* [EMC2 Documentation](EMC2_Documentation.html)
* [MakefileDeMystified](MakefileDeMystified.html)
* [DeveloperTipsAndTricks](DeveloperTipsAndTricks.html)
* [BooksToRead](BooksToRead.html)

## [Whitepapers_for_reference](Whitepapers_for_reference.html)

* Moved to a separate page, list was getting long!

## Developer Checklists

* [ReleaseCheckList](ReleaseCheckList.html)

## Developers
(short list with links to people working on emc; changeset count is from
5/29/2009)

|| Author               || Changes || Last activity || Git change? ||
|| [JeffEpler](JeffEpler.html)            || 2654 || May 2009 || In favor ||
|| [JohnKasunich](JohnKasunich.html)         ||  899 || May 2009 || In favor ||
|| [ChrisRadek](ChrisRadek.html)           || 1183 || May 2009 || In favor ||
|| [Alex_Joni](Alex_Joni.html)        || 1062 || May 2009 || In favor ||
|| Chris Morley         ||  244 || May 2009 || ?? ||
|| John Thornton        ||  878 || May 2009 || In favor ||
|| Sebastian Kuzminsky  ||  300 || May 2009 || In favor ||
|| Eric H. Johnson      ||   27 || Apr 2009 || ?? ||
|| Francis Tisserant    ||  174 || Mar 2009 || In favor ||
|| Stephen Wille Padnos ||  134 || Mar 2009 || In favor ||
|| Florian Hahn         ||   67 || Mar 2009 || ?? ||
|| ben lipkowitz        ||   69 || Mar 2009 || In favor ||
|| Jarl Stefansson      ||    8 || Feb 2009 || In favor ||
|| [Rayhenry](Rayhenry.html)         ||  137 || Sep 2008 || In favor ||
|| [KennethLerman](KennethLerman.html)        ||   21 || Jul 2008 || In favor ||
|| Jon Elson            ||   26 || Jun 2008 || ?? ||
|| [LawrenceG]          ||    1 || Dec 2007 || In favor ||
|| [Anders Wallin](http://www.anderswallin.net) ||   92 || Nov 2007 || ?? ||
|| Peter G. Vavaroutsos ||  107 || Oct 2007 || ?? ||
|| Matt Shaver          ||   27 || Mar 2007 || In favor ||
|| Frank Jungclaus, DL9BDF ||   10 || Feb 2007 || ?? ||
|| Bas Laarhoven        ||    2 || Sep 2006 || ?? ||
|| Daniel Nilsson       ||    2 || Jan 2006 || ?? ||
|| Paul Corner          ||  216 || Nov 2005 || ?? ||
|| Keith Rumley         ||    1 || May 2005 || ?? ||
|| Fred Proctor         ||   16 || Apr 2005 || ?? ||
|| EBo                  ||    1 || Oct 2004 || ?? ||
|| Martin Kuhnle        ||    4 || Oct 2004 || ?? ||
|| Steve Stallings      ||    1 || Apr 2004 || In favor ||

