### Activator Type: _Ranged Shot_

- _Directly Activated_, default false
- _Minimum Charge_, default 0, any float between 0 and 1

This activator will activate its effects when the gem wielding player shoots an arrow from a bow (via ArrowLooseEvent). There is no "other" entity involved.

If directly activated is enabled, this activator will only trigger if the gem is socketed on the bow being shot, otherwise it will work in any slot.

Minimum Charge defines how far the bow needs to be drawn, with 1 being a fully drawn bow. Shots that are too weak to fire an arrow never activate.

This activator provides the arrow loose event to its effects, so [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) can be used to cancel the shot.

Example activating on full shots:

```
"Activator": {
	"Activator Type": "Ranged Shot",
	"Directly Activated": true,
	"Minimum Charge": 1
}
```
