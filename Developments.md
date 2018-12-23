- [x] modularise TD components
- [x] **TD:** fix error from empty parameter (was actually missing OSC in nodes...)
- [ ] _ongoing_ split into files: synthdefs, library...
- [ ] split scmapper into multiple classes: parameter, group, 
- [ ] rewrite mapper to not have to specify everywhere `\group`
- [ ] **TD:** add template for iteration
- [ ] test a patch with open stage control
- [ ] add a check for `NetAddr.langPort == 57120`, of invalid add warning or something
- [ ] add`~mapper.newIDAlt(\group, channels, alternations, \instrument)` `Pseq(~mapper.newID(\test, 4, \l1_simpleSines).clump(2), inf)`
- [ ] shortcut to automagically get arguments of current UGEN and default and write them all out
<br/>

- [ ] pbinds: wait for fadeout/last sound before stopping Bus
- [ ] check if different postfixes from single control works
- [ ] add option to have multiple busses in one group
- [ ] sending audio between groups
- [ ] autocreate control busses for pattern sequences? -> or only wanted ones
- [ ] route everything to a master bus
- [ ] rewrite hardware mapping system
- [ ] make functions for play/stop/presets etc... for future UI and automatisation
- [ ] multiple notefx chaining
- [ ] routing from proxysynth to pbind
- [ ] generic mixing/sculpting fx: lowpass, reverb... etc

- [ ] **metactrl:** interpolating through preset list, with deviation
- [ ] **metactrl:** action button, accumulates actions for simulteanous execution
- [ ] **metactrl:** shiftall up/down, randomize all
- [ ] **metactrl:** automatic trajectory (different easings) over X time
- [ ] **metactrl:** represent all controls as XY or single multifader
- [ ] **architecture:** make a diagram of current library