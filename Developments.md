### routing concepts

looking for ability to create a complex chain, for example: pbind-> proxyFX -> groupFX -> masterFX.
There is a recuring structure with group/bus fx, that SCMproxy is a good candidate for, reutilizing it but not going too far from the original use?
And also some sideways connections, share control or audio signals between generators to cross-modulate.
There is also the idea to be able to replace group/master generic mixing tools live.

Outputs need to be unified right now. Group, pattern and proxy should all have the same output via bus system

### SCM devs
- [ ] release fade synth
- [ ] **routing** test configurable multichannels for the project (for quad...) (incidence on chainProxy)
- [ ] **TD** add/tweak collect to OSC (rewrite TD receive mecanisms)
- [ ] **TD** add ID / ID overlap (multiple instrument per pattern replyID? -> all good, with ppar it's seperated)
- [ ] **metactrl** start with jump, presets, and moveall up/down
- [ ] **routing** split routing into groupFX?
- [ ] **routing** add listen?
- [ ] **routing** setup empty master/groupFX to be replaced
- [ ] **routing** bug chase/global testing/sketches
- [ ] **routing** sideways ctrl connections (pbind -> proxy, proxy -> pbind, proxy -> proxy...)
- [ ] noteFX and synthlib, upload to separate git?
- [ ] add `getPattern`, `getProxy`
- [ ] should controls be in group or pattern? (how do the two layers interact/share functionality?) operate metactrl at both levels
- [ ] configurable variables for pattern (quant, fadein/out)
- [ ] bus starts playing a bit too early, quantize synth start with pmono? (not too bad if bus is silent)
- [ ] add fadeout synth for pbind bus player free
- [ ] neh - have SCMproxy and SCMpattern be polymorphic and in a single list?
- [x] **routing** clean up bussing on group and master level
- [x] **routing** group bus
- [x] **routing** master bus
- [x] **routing** add functional bus fadeout/in synth
- [x] controllers feedback
- [x] add `getCtrl`
- [x] fix bus/pattern play/stop
- [x] **routing** pattern chainProxyFX
### metactrl

- [ ] **metactrl:** interpolating through preset list, with deviation
- [ ] **metactrl:** action button, accumulates actions for simulteanous execution
- [ ] **metactrl:** shiftall up/down, randomize all
- [ ] **metactrl:** automatic trajectory (different easings) over X time
- [ ] **metactrl:** represent all controls as XY or single multifader
- [ ] **metactrl:** load presets in fractional steps, with fader weight or in sequence (one parameter delayed from the last)
- [ ] **metactrl:** lag ctrls
- [ ] **ctrlrs:** for only feedback for osc, for midi mapping solutions??

### Tests
- [ ] check if different postfixes from single control works, in allmap: `ctrlName = ctrlName + postfix`
- [ ] test a patch with open stage control

### architecture
- [ ] seperate the functionality from the osc listeners, for example save/load ...etc
- [ ] split scmapper into multiple classes: group, parameter,
- [ ] rewrite mapper to not have to specify everywhere `\group`
- [ ] make a universal set function, for preset load, osc, midi... etc
- [ ] make functions for play/stop/presets etc... for future UI and automatisation
- [ ] *modularity* add option to have multiple busses in one group
- [ ] go through all places where `ctrlrs` is used and make it cross-compatible with open-stage-control and lemur
- [ ] *modularity* sending audio between groups
- [ ] *modularity* route everything to a master bus
- [ ] make it surround/quad capable 
- [ ] ctrlr loading menu - gather groups names in datastructure and send them automatically `.sendLoadData`. 
- [ ] get a pfunc for parameter already created to assign a second time (doable by just storing pMap into variable?
- [ ] new busMapping asMap Synthdef system (for min/max range and add to Pfunc?)
- [ ] add a check for `NetAddr.langPort == 57120`, if invalid add warning or something
- [ ] **architecture:** make a diagram of current library


tagged: todo pass2
- [ ] presets, modifiable preset directory, don't hardcode
- [ ] unmap twister if it's getting remapped
- [ ] synchronise touchdesigner play/stop with controllers
- [ ] ability to access methods of OSC (like play etc) through code
- [ ] ability to map a function to a button (for complex changes or controlling other stuff...)
- [ ] add variable for sendReply impulse frequency (currently 60)


### TouchDesigner

- [ ] **TD:** add template for iteration
- [ ] **TD:** optimize morphing presets, use internal memory and chops

### other
- [ ] editor shortcut to automagically get arguments of current UGEN and default values and write them all out
- [ ] for replyID, find a way to reduce array size if voice count is reduced?
- [ ] pbinds: wait for fadeout/last sound before stopping Bus
- [ ] autocreate control busses for pattern sequences? -> or only wanted ones
- [ ] rewrite hardware mapping system
- [ ] multiple notefx chaining
- [ ] routing from proxysynth to pbind
- [ ] generic mixing/sculpting fx: lowpass, reverb... etc
- [ ] automatically generate UI


### Done
- [x] does mapping a bus work with multichannel osc value? `pgroups[pGroupName][\ctrls][ctrlName][\bus].set(defaultValue.linlin(0,1,minMap,maxMap));//set default value, can it be array?`
- [ ] _ongoing_ split into files: synthdefs, library...
- [x] comment/refactor fall code _(1/2 done)_
- [x] modularise TD components
- [x] **TD:** fix error from empty parameter (was actually missing OSC in nodes...)
- [x] add`~mapper.newIDAlt(\group, channels, alternations, \instrument)` `Pseq(~mapper.newID(\test, 4, \l1_simpleSines).clump(2), inf)`
- [x] remove `+/+` everywhere, buggy on windows
- [x] port changes done on PC