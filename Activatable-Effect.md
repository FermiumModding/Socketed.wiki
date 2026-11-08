- _Activator_, required, some effects require a specific Activator
- _Targets_, required, at least one
- _Tooltip Key_, optional, lang key

An activatable effect applies its effect on the provided [target(s)](https://github.com/fonnymunkey/Socketed/wiki/Targets) when an [activator](https://github.com/fonnymunkey/Socketed/wiki/Activators) activates it. All activatable gems will have to provide an activator and at least one target.

By default, the tooltip of an activatable effect is generated from the effect, its activator and its targets. If a tooltip key is defined, that lang key is used as the whole tooltip line instead, which is useful when the generated text gets too long or doesn't describe the effect well.