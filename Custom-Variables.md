Custom variables allow you to decrease the number of calculations made, and make things look cleaner.

***

Custom variables can be registered in [`variables.json`](https://github.com/fishcute/Celestial/wiki/JSON-Files#variablesjson).
In this JSON file, you can register custom variables that you can use in equations.

### Entries:
- `variables`, _JSON Object list_: The list of [variables](https://github.com/fishcute/Celestial/wiki/Custom-Variables#variable) to register

Example:
```
"variables": [
  	{
		"name": "variableA",
		"value": "#skyAngle / 2"
	},
	{
		"name": "isUsingRangedWeapon",
		"value": "(#isUsing(bow) | #isUsing(crossbow)) | #isUsing(trident)",
		"update_frequency": 1
	},
	{
		"name": "incrementValue",
		"value": "#incrementValue + 1",
		"update_frequency": 20
	}
]
```
This will create three variables. 
- The first variable is named "variableA", and it will return the angle of the sky divided by two.
- The second variable is named "isUsingRangedWeapon", and will return whether or not the player is using a bow, a crossbow, or a trident.
- The third variable is named "incrementValue", and every second it will increment its value by 1.

## Variable

Allows you to store values and make equations look more organized.

***

Variables will only be updated once per tick (unless the update_frequency value is greater than 0, then it will be updated after a number of ticks have passed).

Variables can be registered in the `variables` list.

[Pre-existing variables](https://github.com/fishcute/Celestial/wiki/Equations#variables) cannot be overridden. If a variable is named after a pre-existing variable, it will return the value of the pre-existing variable.

### Entries:
- `name`, _String_: The name of the variable. Does not need to include a # at the start. Example: If the variable name is "getObjectAlpha", the usable variable will be named "#getObjectAlpha".
- `value`, _Equation_: The value of the variable. Can include other custom variables and itself.
- `update_frequency`, _Integer_: How often the value of the variable will be updated (Higher values will make the variable update less frequently, but will improve performance).

### Incremental Values
Custom variables can have an incremental value. This can be achieved by including a variable in it's own value.

As an example, say we have a variable named "moonRotation". In order to make this variable have an incremental value, the variable must be included in it's own value along with another value to be incremented by.

```
{
	"name": "moonRotation",
	"value": "#moonRotation + 1"
}
```

Every tick, moonRotation will be incremented by 1. How often this variable is incremented by can be changed using `update_frequency`.

```
{
	"name": "moonRotation",
	"value": "#moonRotation + 1",
	"update_frequency": 20
}
```

Now this variable will only be updated every second.

If we wanted to add this value to another value, say "#skyAngle", we would not change moonRotation. Instead, we would want to create a new variable like this:
```
{
	"name": "moonRotationAngle",
	"value": "#moonRotation + #skyAngle"
}
```

If we were to add #skyAngle to the value of moonRotation, then the value of that variable would increment by the value of #skyAngle. With this variable above, it will not affect moonRotation, and both values will be added on to each other.

When a resource pack reload occurs, the value of the variable will get reset to it's original value.