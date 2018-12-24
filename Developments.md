- [x] modularise TD components
- [x] **TD:** fix error from empty parameter (was actually missing OSC in nodes...)
- [x] add`~mapper.newIDAlt(\group, channels, alternations, \instrument)` `Pseq(~mapper.newID(\test, 4, \l1_simpleSines).clump(2), inf)`
- [x] remove `+/+` everywhere, buggy on windows

<br/>

- [ ] _ongoing_ split into files: synthdefs, library...
- [ ] comment/refactor fall code _(1/3 done)_
- [ ] port changes dones on PC

- [ ] check if different postfixes from single control works
- [ ] test a patch with open stage control
- [ ] add a check for `NetAddr.langPort == 57120`, if invalid add warning or something
- [ ] shortcut to automagically get arguments of current UGEN and default and write them all out


<br/>

### architecture

- [ ] split scmapper into multiple classes: parameter, group, 
- [ ] rewrite mapper to not have to specify everywhere `\group`
- [ ] make functions for play/stop/presets etc... for future UI and automatisation
- [ ] *modularity* add option to have multiple busses in one group
- [ ] go through all places where `ctrlrs` is used and make it cross-compatible with open-stage-control and lemur
- [ ] *modularity* sending audio between groups
- [ ] *modularity* route everything to a master bus
- [ ] make it surround/quad capable 
- [ ] ctrlr loading menu - gather groups names in datastructure and send them automatically `.sendLoadData`. tagged: todo pass2
- [ ] presets, modifiable preset directory, don't hardcode
- [ ] make a universal set function, for preset load, osc, midi... etc
- [ ] controls setting, forward to touch designer chops `[\touchAddr]` add a control receiving node in TD

<br/>

### TouchDesigner

- [ ] **TD:** add template for iteration
- [ ] **TD:** optimize morphing presets, use internal memory and chops

<br/>

- [ ] for replyID, find a way to reduce array size if voice count is reduced?
- [ ] pbinds: wait for fadeout/last sound before stopping Bus

- [ ] autocreate control busses for pattern sequences? -> or only wanted ones
- [ ] rewrite hardware mapping system
- [ ] multiple notefx chaining
- [ ] routing from proxysynth to pbind
- [ ] generic mixing/sculpting fx: lowpass, reverb... etc

### metactrl

- [ ] **metactrl:** interpolating through preset list, with deviation
- [ ] **metactrl:** action button, accumulates actions for simulteanous execution
- [ ] **metactrl:** shiftall up/down, randomize all
- [ ] **metactrl:** automatic trajectory (different easings) over X time
- [ ] **metactrl:** represent all controls as XY or single multifader
- [ ] **architecture:** make a diagram of current library