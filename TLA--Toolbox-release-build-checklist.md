# TLA<sup>+</sup> Toolbox release build checklist

This checklist is by no means exhaustive but supposed to cover the main TLA<sup>+</sup> Toolbox functionality. Ideally, this list is checked on all provided platforms/architectures: Windows, Mac and Linux.

## Startup

* - [ ] Install TLA<sup>+</sup>Toolbox from [zip file](http://tla.msr-inria.inria.fr/tlatoolbox/staged/products) for your platform/architecture (do not overwrite/replace your old Toolbox installation)
* - [ ] Check that your existing specs still show up in the Toolbox's spec explorer

## Update Manager

* Install previous TLA<sup>+</sup>Toolbox release from [zip file](http://tla.msr-inria.inria.fr/tlatoolbox/products), i.e. if the upcoming release is 1.5.3, install 1.5.2.
* Open and change the toolboxUpdate/uri to point to the upcoming release at "http\://lamport.org/tlatoolbox/staged/toolboxUpdate"
  * `find . -iname *.prefs | xargs sed -i.bak 's/tlatoolbox\/toolboxUpdate/tlatoolbox\/staged\/toolboxUpdate/g'`
  * or manually:
    * p2\org.eclipse.equinox.p2.engine\org.eclipse.equinox.p2.artifact.repository.prefs
    * p2\org.eclipse.equinox.p2.engine\org.eclipse.equinox.p2.metadata.repository.prefs
    * p2\org.eclipse.equinox.p2.engine\profileRegistry\DefaultProfile.profile\.data\.settings\org.eclipse.equinox.p2.metadata.repository.prefs
    * p2\org.eclipse.equinox.p2.engine\profileRegistry\DefaultProfile.profile\.data\.settings\org.eclipse.equinox.p2.artifact.repository.prefs
* Start the Toolbox and wait for it to prompt to install an available update
* - [ ] Install update and restart, Toolbox starts up correctly
* Check new [update location mechanism](https://github.com/tlaplus/tlaplus/commit/1a20ddf94585c042dd21e575753c485f10b3f867) s.t. each release has its own/dedicated update URL

## Basic Functionality

* - [ ] Create a new spec: File > Open Spec > Add New Spec... > DijkstraMutex
  * - [ ] Type in some PlusCal and translate to TLA<sup>+</sup> (copy&paste from below)
  * Modify the root module in the TLA+ editor
  * - [ ] Restore previous revision of root module: Right click in editor > Replace With... > Previous from Local History

* - [ ] Generate PDF: File > Produce PDF Version
  * - [ ] PDF shows up in built-in viewer (default)
  * - [ ] PDF shows up in external/system viewer: File > Preferences > TLA+ Preferences > PDF Viewer > Untick "Use built-in PDF viewer" followed by File > Produce PDF version

* - [ ] Quick Access (Ctrl+Shift+A) opens up
  * - [ ] Resize Quick Access dialog and reopen, remembers size and position
  * - [ ] Quick Access dialog can open a spec, model and closed spec (tick Options > Show closed specs)

* - [ ] Create a new model: TLC Model Checker > New Model...
  * Declare **Proc** model parameter to be an untyped Set of Model Values: {p1,p2,p3,p4}

*  Run TLC on a model (takes about five minutes with two workers on a reasonably modern computer)
   * Reduce auto-lock time to 1 minute: File > Preferences > TLA+ Preferences > TLC run auto-lock time (in minutes) > 1
   * Reduce warning threshold: File > Preferences > TLA+ Preferences > “Minimum spec storage display in kb” > 
   * - [ ] Click green run button in model editor, model checking starts, Threshold marker shows up, model is locked
   * - [ ] Hit "F11" keystroke, model checking starts, Threshold marker shows up, model is locked

* - [ ] Rename a specification and check that it still opens up, all models are present

* - [ ] Import an existing spec into the Toolbox: File > Open Spec > Add New Spec...
* - [ ] Closing imported spec opens welcome view: File > Close spec
  * - [ ] Welcome view shows correct version number and date of upcoming release

## Error Trace

* Add invariant **pc[p1] = pc[p2]** to DijkstraMutex model
* - [ ] Running TLC causes TLC Errors view to open up showing an error trace consisting out of two states
  * - [ ] Difference in state's variables indicated by coloring
* Error-Trace Exploration
  * - [ ] Add and Explore expression **pc[p1] = "Li0"**
  * - [ ] Error trace correctly evaluates expression
  * - [ ] Restore removes exploration markers

## Distributed TLC

* Set DijkstraMutex model to use distributed TLC: How to run section > Run in distributed mode > "ad hoc" (might want to re-declare **Proc** to {p1,p2,p3})
* Open webbrowser on http://localhost:10996
  * - [ ] Written instructions for distributed TLC show up
  * - [ ] Hit the first "Launch worker from browser"
    * - [ ] Check Toolbox code is correctly signed by starting a worker from the browser (no Java security warning)
    * - [ ] Worker connects to master
  * - [ ] Master shows correct model checking result (similar to non-distributed) when worker terminates

## Cloud Distributed TLC (requires Azure or AWS account)

* Follow [help instructions](https://tla.msr-inria.inria.fr/tlatoolbox/doc/cloudtlc/index.html) to setup and run cloud distributed TLC
* - [ ] Running model checking eventually causes the Toolbox to show a dialog that opens the system's webbrowser
* - [ ] Provided model checking lasts long enough, the browser shows a Munin page with OS and TLC statistics
* - [ ] Upon termination, result email is sent to "Result mailto address"
  * - [ ] Attached MC.out can be loaded into the Toolbox on the "Model Checking Results" page of the Model Editor
* - [ ] Cloud instance terminated successfully and does not continue to cost money

    
## Help System

* - [ ] About dialog shows correct version numbers and dates: Help > About
* - [ ] Help system opens up correctly: Help > Dynamic Help > Contents
* - [ ] Keyword search returns reasonable results: Help > Dynamic Help > Search > Search expression: "model"
* - [ ] Can navigate through help pages via links, images show up correctly

## TLAPS/TLAPM

TBD



***

    --------------------------- MODULE DijkstraMutex ---------------------------
    EXTENDS Integers
    
    CONSTANT Proc 
    
    (*********
    Here is the PlusCal version of this algorithm.
    
     --algorithm Mutex 
     { variables b = [i \in Proc |-> TRUE], c = [i \in Proc |-> TRUE], k \in Proc;
       process (P \in Proc)
         variable temp ;
         { Li0: while (TRUE)
                 {      b[self] := FALSE;
                   Li1: if (k # self) { Li2: c[self] := TRUE;
                                       Li3a: temp := k;
                                       Li3b: if (b[temp]) { Li3c: k := self } ;
                                       Li3d: goto Li1
                                      };
                  Li4a: c[self] := FALSE;
                        temp := Proc \ {self};
                  Li4b: while (temp # {})
                         { with (j \in temp) 
                            { temp := temp \ {j};
                              if (~c[j]) { goto Li1 }
                            }
                         };                       
                    cs: skip;  \* the critical section
                   Li5: c[self] := TRUE;
                   Li6: b[self] := TRUE;
                   ncs: skip  \* non-critical section ("remainder of cycle")
                 }
         }
     }
    *********)
    =============================================================================
