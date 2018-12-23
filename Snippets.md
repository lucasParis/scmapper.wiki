---
##### Create Mapper
```
~mapper = ~mapperMaker.value;
```

##### Proxy Module
```
~mapper.proxySpace[\groupname] = {};
~mapper.newProxyGroup(\groupname, listen, targetGroup);
```

##### Proxy signal to TD
```
~mapper.sendSignal(\groupname, \name, signal);
```
##### Sending synthdef signals to TD
```
\replyID, ~mapper.newID(\groupname, numChannels, \l1_synthName)
```

##### Sending synthdef signals to TD with sequenced overlap
```
\replyID, ~mapper.newIDOverlap(\groupname, poly, overlap, \l1_synthName)
```


##### Pattern Module
```
~mapper.newPGroup(\groupname, ~pattern, 0); //groupname, pattern, quant
```

##### Pattern mapping
```
~mapper.pMap(\groupname, \parameterName, defaultValue, \postfix)
```

##### Bus mapping
```
~mapper.bMap(\groupname, \parameterName, defaultValue, min, max \postfix)
```

##### Chain Proxy
```
~mapper.chainProxyFX(\groupname,
	{
		var src;
		src = In.ar(~mapper.pbus(\groupname),2);
	}
);
```

##### Map encoder
```
~mapper.linkEncoder(\groupname, \parameterName, encoderIndex);
```

##### Map button
```
~mapper.linkButton(\groupname, \parameterName, buttonIndex, toggleMode);
```

##### Setup preset
```
~mapper.setupPreset(\groupname, \presetName, presetIndex);
```


##### Set tempo
```
~mapper.setTempo(60);
```