##### New Pbind Module
```
"~/Documents/GitHub/scmapper/scmapper.scd".standardizePath.load;

~here = NetAddr.new("127.0.0.1", 57120);
(
~mapper = ~mapperMaker.value;
~mapper.setTempo(105);

~pat = Pbind(
	\dur, 1,
);
~mapper.newPGroup(\test, ~pat, 0);

{~here.sendMsg("/test/pctrl/play/x", 1);}.defer(1.2);//play pattern

)

```