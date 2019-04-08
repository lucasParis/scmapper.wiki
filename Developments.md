### SCM devs
- [ ] triggering manually a pattern
- [ ] basic routing
- [ ] more patternFX
- [ ] better UI feedback
- [ ] **metactrl** start with jump, presets, and moveall up/down
- [ ] easy pattern playing stopping
- [ ] proxy replacement /layering
- [ ] should menu items be SCMctrl? for future preset/synchro etc...
- [ ] configurable variables for pattern (quant, fadein/out) (set by menu)
- [ ] add `getPattern`, `getProxy`
- [ ] new functionality: multistream pattern play/stop


### metactrl
- [ ] start with preset and jump (unify the two?)
- [ ] **metactrl:** interpolating through preset list, with deviation
- [ ] **metactrl:** action button, accumulates actions for simulteanous execution
- [ ] **metactrl:** shiftall up/down, randomize all
- [ ] **metactrl:** automatic trajectory (different easings) over X time
- [ ] **metactrl:** represent all controls as XY or single multifader
- [ ] **metactrl:** load presets in fractional steps, with fader weight or in sequence (one parameter delayed from the last)
- [ ] **metactrl:** lag ctrls
- [ ] **ctrlrs:** for only feedback for osc, for midi mapping solutions??
- [ ] should controls be in group or pattern? (how do the two layers interact/share functionality?) operate metactrl at both levels, setup groups for splitting parameters

### Lemur
- [ ] transfer mixer effects/volume to a generic bus fx applies to all
- [ ] everthing on one page, one menu?, good show/hide management
- [ ] dynamic mixer, only show currently playing module? (not good to prepare transitions)
- [ ] a



### TouchDesigner
- [ ] **TD:** add template for iteration voices
- [ ] **TD:** optimize morphing presets, use internal memory and chops (efficient preset interpolation)
- [ ] test new td for python efficiency
- [ ] save TD trigger receiving to library

### Routing
- [ ] sideways ctrl connections (pbind -> proxy, proxy -> pbind, proxy -> proxy...)
- [ ] cleanup routing/groups hierachy
- [ ] **routing** setup empty master/groupFX to be replaced
- [ ] generic bus FX applies to all modules? replacable live (per module?)?
- [ ] autocreate control busses for pattern sequences? -> or only wanted ones



### bug & cleanup
- [ ] better start stop workflow and master structure
- [ ] finer tempo control range

### Tests
- [ ] test a patch with open stage control

### architecture
- [ ] *modularity* sending audio between groups
- [ ] ability to map a function to a button (for complex changes or controlling other stuff...)
- [ ] make a universal set function, for preset load, osc, midi... etc
- [ ] rewrite hardware midi mapping system
- [ ] presets, modifiable preset directory, don't hardcode
- [ ] editor shortcut to automagically get arguments of current UGEN and default values and write them all out
- [ ] for replyID, find a way to reduce array size if voice count is reduced?
- [ ] multiple notefx chaining
- [ ] generic mixing/sculpting fx: lowpass, reverb... etc
- [ ] automatically generate UI
- [ ] **architecture:** make a diagram of current library
- [ ] go through all places where `ctrlrs` is used and make it cross-compatible with open-stage-control and lemur
- [ ] ctrlr loading menu - gather groups names in datastructure and send them automatically `.sendLoadData`.

### Done
- [x] test feedback of a list, ctrl might need *
- [x] add variable for sendReply impulse frequency (currently 60)
- [x] synchronise touchdesigner play/stop with controllers
- [x] multiipad x y z and physics bug
- [x] bug chase/global testing/sketches
- [x] replace masterFX with SCMGroup structure, so all group functionality is automatically in the master
- [x] add listen?
- [x] test dual controller
- [x] stopping proxies when creating them
- [x] **TD** how to add trigger (from sendTrigger)
- [x] **ctrl** on set send to TD
- [x] **TD** test sendReply synths
- [x] **routing** test configurable multichannels for the project (for quad...) (incidence on chainProxy)
- [x] **TD** add/tweak collect to OSC (rewrite TD receive mecanisms)
- [x] bus starts playing a bit too early, quantize synth start with pmono? (not too bad if bus is silent)
- [x] **TD** code sendSignal
- [x] release fade synth
- [x] add fadeout synth for pbind bus player free
- [x] **routing** clean up bussing on group and master level
- [x] **routing** group bus
- [x] **routing** master bus
- [x] **routing** add functional bus fadeout/in synth
- [x] controllers feedback
- [x] add `getCtrl`
- [x] fix bus/pattern play/stop
- [x] **routing** pattern chainProxyFX
- [x] **routing** split routing into groupFX?
- [x] **TD** eventToTD multiple instruments in same group? add pattern name?
- [x] **TD** add ID / ID overlap (multiple instrument per pattern replyID? -> all good, with ppar it's seperated)
- [x] noteFX and synthlib, upload to separate git? nope
- [x] neh - have SCMproxy and SCMpattern be polymorphic and in a single list?
- [x] does mapping a bus work with multichannel osc value? `pgroups[pGroupName][\ctrls][ctrlName][\bus].set(defaultValue.linlin(0,1,minMap,maxMap));//set default value, can it be array?`
- [x] comment/refactor fall code _(1/2 done)_
- [x] modularise TD components
- [x] **TD:** fix error from empty parameter (was actually missing OSC in nodes...)
- [x] add`~mapper.newIDAlt(\group, channels, alternations, \instrument)` `Pseq(~mapper.newID(\test, 4, \l1_simpleSines).clump(2), inf)`
- [x] remove `+/+` everywhere, buggy on windows
- [x] port changes done on PC
- [x] check if different postfixes from single control works, in allmap: `ctrlName = ctrlName + postfix`
- [x] pbinds: wait for fadeout/last sound before stopping Bus

### Old done
- [x] split scmapper into multiple classes: group, parameter,
- [x] rewrite mapper to not have to specify everywhere `\group`
- [x] make functions for play/stop/presets etc... for future UI and automatisation (seperate the functionality from the osc listeners, for example save/load ...etc)
- [x] *modularity* add option to have multiple busses in one group
- [x] *modularity* route everything to a master bus
- [x] make it surround/quad capable
- [x] get a pfunc for parameter already created to assign a second time (doable by just storing pMap into variable?
- [x] new busMapping asMap Synthdef system (for min/max range and add to Pfunc?)
- [x] add a check for `NetAddr.langPort == 57120`, if invalid add warning or something
- [x] ability to access methods of OSC (like play etc) through code