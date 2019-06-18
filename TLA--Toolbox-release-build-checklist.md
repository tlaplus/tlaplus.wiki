# TLA<sup>+</sup> Toolbox release build checklist

This checklist is by no means exhaustive but supposed to cover the main TLA<sup>+</sup> Toolbox functionality. Ideally, this list is checked on all provided platforms/architectures: Windows, macOS and Linux.

## Startup

* - [ ] Install TLA<sup>+</sup>Toolbox from [zip file](http://tla.msr-inria.inria.fr/tlatoolbox/staged/products) for your platform/architecture (do not overwrite/replace your old Toolbox installation)
* - [ ] Check that your existing specs still show up in the Toolbox's spec explorer

## Update Manager

* Beginning with the 1.6.0 TLA<sup>+</sup>Toolbox release, the p2 update site will be tied to a release number (e.g http://lamport.org/tlatoolbox/branches/1.6.0/toolboxUpdate/ ). For testing releases starting with 1.6.0:
* - [ ] Check the preference-set [update location mechanism](https://github.com/tlaplus/tlaplus/commit/1a20ddf94585c042dd21e575753c485f10b3f867) to ensure that the release has its release-specific update URL.
* For testing releases after 1.6.0:
* - [ ] Start the Toolbox and wait for it to prompt to install an available update; install update and restart - Toolbox starts up correctly

## Basic Functionality

* - [ ] Create a new spec: File → Open Spec → Add New Spec... → DijkstraMutex
  * - [ ] Type in some PlusCal and translate to TLA<sup>+</sup> (copy&paste from below)
  * Modify the root module in the TLA+ editor
  * - [ ] Restore previous revision of root module: Right click in editor: Replace With... → Previous from Local History

* - [ ] Generate PDF: File → Produce PDF Version
  * - [ ] PDF shows up in external/system viewer

* - [ ] Quick Access (M1+Shift+A) opens up
  * - [ ] Resize Quick Access dialog and reopen, remembers size and position
  * - [ ] Quick Access dialog can open a spec, model and closed spec (tick Options → Show closed specs - dialog must be closed and opened after this ticking to see change)

* - [ ] Create a new model: TLC Model Checker → New Model...
  * Declare `Proc` model parameter to be an untyped Set of Model Values: `{p1,p2,p3,p4}`

*  Run TLC on a model (takes about five minutes with two workers on a reasonably modern computer)
   * Reduce warning threshold: File > Preferences → TLA+ Preferences → “Minimum spec storage display in kb”
   * **ldq sez: There is no longer a model lock, and changing the minimum storage spec to 50KB had no user observable effect.**
   * - [ ] Click green run button in model editor, model checking starts, Threshold marker shows up, model is locked
   * - [ ] Hit "F11" keystroke (or TLC Model Checker → Run Model on macOS,) model checking starts, Threshold marker shows up, model is locked

* - [ ] Rename a specification and check that it still opens up, all models are present

* - [ ] Import an existing spec into the Toolbox: File → Open Spec → Add New Spec...
* - [ ] Closing imported spec opens welcome view: File → Close spec
  * - [ ] Welcome view shows correct version number and date of upcoming release
    * **ldq sez: still versioned at 1.5.8**

## Error Trace

* Add invariant `pc[p1] = pc[p2]` to DijkstraMutex model
* - [ ] Running TLC causes TLC Errors view to open up showing an error trace consisting out of two states
  * - [ ] Difference in state's variables indicated by coloring
* Error-Trace Exploration
  * - [ ] Add expression `pc[p1] = "Li0"` and then click Explore
  * - [ ] Error trace correctly evaluates expression
  * - [ ] Restore removes exploration markers

## Distributed TLC

* Set DijkstraMutex model to use distributed TLC: How to run section on the Model Overview tab and choose "Ad Hoc" in the combobox (might want to re-declare `Proc` to `{p1,p2,p3}`)
* Note that TLC must be run using Java 8, not Java 11 because Java Web Start has been removed from Java 11
* Open web browser to http://localhost:10996
  * - [ ] Written instructions for distributed TLC show up
  * - [ ] Hit the first "Launch worker from browser"; on macOS it is easier to follow the instructions for a headless server as javaws doesn't get installed correctly in some Java 1.8 JREs.
    * - [ ] Check Toolbox code is correctly signed by starting a worker from the browser (no Java security warning)
    * - [ ] Worker connects to master
  * - [ ] Master shows correct model checking result (similar to non-distributed) when worker terminates

## Cloud Distributed TLC (requires Azure or AWS account)

* Follow [help instructions](https://tla.msr-inria.inria.fr/tlatoolbox/doc/cloudtlc/index.html) to setup and run cloud distributed TLC
* - [ ] Running model checking eventually causes the Toolbox to show a dialog that opens the system's web browser
* - [ ] Provided model checking lasts long enough, the browser shows a Munin page with OS and TLC statistics
* - [ ] Upon termination, result email is sent to "Result mailto address" **ldq sez: using AWS: termination occurred, Munin page was reference-able, and MC.out before that; email was never sent and the instance never shut itself down**
  * - [ ] Attached MC.out can be loaded into the Toolbox on the "Model Checking Results" page of the Model Editor
* - [ ] Cloud instance terminated successfully and does not continue to cost money

    
## Help System

* - [ ] About dialog shows correct version numbers and dates: Help > About
  * **ldq sez: still versioned at 1.5.8**
* - [ ] Help system opens up correctly: Help → Dynamic Help → Contents
* - [ ] Keyword search returns reasonable results: Help → Dynamic Help → Search → Search expression: "model"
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
