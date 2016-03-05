One of the key principles in mind during the development of Octopus.js is making sure that the framework can be easily edited, adapted and expanded. This document details how to define your own methods, classes and helpers.

###Defining custom classes

Custom classes are defined using the *Octopus.core.createClass* function. [Read more about the createClass function](#octopuscorecreateclass-parameters)

####Octopus.core.createClass Parameters

| Parameter | Data type | Description |
| --- | --- | --- |
| className | String | This is the name of the class that you are creating. You can then create an instance of a class with Octopus.*className*() |
| classObject | Object | This is an object containing the properties and methods that construct your object. This is what will be returned when you create an instance of the class |
| extends | Class | The class that this class extends. By extending this class, you inherit all of the properties and methods within the parent class. If no class is defined, this will extend the core.BaseClass class. |
| static | boolean | If true, an instance of this class will be made and registered to the helpers array. Helpers are global objects. |

####Example code

```
Octopus.core.createClass('PhysicsRect',{
	fillColor : false,
	strokeColor : false,
	width : 0,
	height: 0,
	start : function(x, y, w, h, fill, stroke, disableGravity) {
		this.fillColor = fill;
		this.strokeColor = stroke;	
		this.position = {x : x, y : y};
		this.width = w;
		this.height = h;
		
		this.bounds = {x: x, y: y, w: w, h: h};
		this.gravityEnabled = !disableGravity;
	},
	render : function(ctx) {
			
		ctx.beginPath();
		ctx.rect(this.position.x, this.position.y, this.width, this.height);
		ctx.strokeStyle = this.strokeColor;
		ctx.fillStyle = this.fillColor;
		ctx.stroke();
		ctx.fill();
		ctx.closePath();
	}
}, Octopus.PhysicsObject);
```

###Pre-defined methods

These methods are pre-defined in the core.BaseClass class, and form the fundamental framework of the Octopus game loop.

**start()**

This function is called immediately after an instance of a class is created. By default it has no parameters.

**beforeUpdate(ctx)**

beforeUpdate is called before a frame is rendered

**update(ctx)**

update is called when the frame is rendered

**afterUpdate(ctx)**

afterUpdate is called after the frame is rendered

###Adding custom global Methods

If you want to add a method to the core Octopus object you can use *Octopus.extendMethods*

| Parameter | Data type | Description |
| --- | --- | --- |
| methodName | String | The name of the method. The method can be called using Octopus.methods.*methodName* |
| method | function | The function to call |

```
Octopus.extendMethods('getPhysicsObjects', function() {
	var cache,
		frame = Time.frame;
	if (cache = Cache.getValue('Physics_physicsObjects'))
		return cache;
	var objects = Octopus.objects,
		physicsObjects = [];
	
	for (var o in objects)
		if (objects[o].physicsEnabled)
			physicsObjects.push(objects[o]);
	
	Cache.setValue('Physics_physicsObjects', physicsObjects);
	//console.log('setCache ' + frame);
	return physicsObjects;
});
```