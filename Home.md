Welcome to the pixi-display wiki!

## User experience

@bqvle

Yeah it's very handy. I don't see any good way of doing proper draw call optimization with 'pure' pixi. We need z-index or layers to do that. let's say you have a player container, you put everything into that container. including the name text (font atlas). you end up with "roughly" 3 draw calls. now add 10 players. since it'll render one player at a time you will end up with about 30 draw calls, switching between your spritesheet and font atlas.

With pixi layers you could add 3 dedicated layers for your player rendering and do something like.

```
PlayerName.parentLayer = NameLayer;
PlayerHealth.parentLayer = HealthLayer;
PlayerBody.parentLayer = PlayerLayer;
```

So now we are back to 3 draw calls.
1. render all bodies
2. render all healthbars
3. render all names

Besides being great for optimization, layers adds some interesting possibilities as well.
We have layers for normal particles, particles with blendmode "add" etc. so most of our particles happens in two draw calls. We also made a special layer for displacement. so adding `parentLayer = displacementLayer` would instantly make our sprite displace the stage. and we can use alpha to adjust the displacement amount.

Check out this predator effect. all it does is render a "clone" of the tank in our displacement layer. then crossfade the alpha between the two tanks.

![predator](https://user-images.githubusercontent.com/12952595/32996016-5852ebe4-cd7d-11e7-8947-e4a6bffc3789.gif)

We are so heavily invested in pixi-layers that we wouldn't be able to migrate to v5 until layers work. Hopefully @GoodBoyDigital / @englercj (and everyone who has a vote in v5) will have a serious look at layers. It's really a great tool, and a missing feature. 

## How to NOT use pixi-display

If your project is simple enough and you dont need sorting THROUGH the stage tree, use simpler approaches. These snippets work with vanilla pixi.js.

### Simple insertion sort

If you want just simple sort inside the container, use this one:

```js
class DContainer extends Container {
  addChildZ(container, zOrder) {
    container.zOrder = zOrder || 0;
    container.arrivalOrder = this.children.length;
    this.addChild(container);
    this.sortChildren();
  }
 
  sortChildren() {
    const _children = this.children;
    let len = _children.length, i, j, tmp;
    for (i = 1; i < len; i++) {
      tmp = _children[i];
      j = i - 1;
      while (j >= 0) {
        if (tmp.zOrder < _children[j].zOrder) {
          _children[j + 1] = _children[j];
        } else if (tmp.zOrder === _children[j].zOrder && tmp.arrivalOrder < _children[j].arrivalOrder) {
          _children[j + 1] = _children[j];
 
        } else {
          break;
        }
        j--;
      }
      _children[j + 1] = tmp;
    }
  };
}
```

## Fast container sort

That one is faster, it tracks changes and sorts only changed elements.

```js
const INF = 1e+100;
let tmpChanged = [], tmpOld = [];
let tmpArrivalCounter = 0;

function awesomeCompare(a, b) {
  if (a.zOrder > b.zOrder) return 1;
  if (a.zOrder < b.zOrder) return -1;
  if (a.arrivalOrder > b.arrivalOrder) return 1;
  if (a.arrivalOrder < b.arrivalOrder) return -1;
  return 0;
}

class SContainer extends PIXI.Container {
  addChildZ(child, zOrder) {
    child.zOrder = zOrder || 0;
    
    // assign those vars whenever new element joins
    
    child.oldZOrder = INF;
    child.arrivalOrder = ++tmpArrivalCounter;
    
    super.addChild(child);
  }
  
  // you can call it every tick - its not heavy
  
  sortChildren() {
    const children = this.children;
    
    let len = children.length;
    for (let i = 0; i < len; i++) {
      const elem = children[i];
     
      if (elem.zOrder !== elem.oldZOrder) {
        tmpChanged.push(elem);
      } else {
        tmpOld.push(elem);
      }
      elem.oldZOrder = elem.zOrder;
    }
    
    if (tmpChanged.length === 0) {
      tmpOld.length = 0;
      return;
    }
    if (tmpChanged.length > 1) {
      tmpChanged.sort(awesomeCompare);
    }
    
    let j = 0, a = 0, b = 0;
    while (a < tmpChanged.length && b < tmpOld.length) {
      if (awesomeCompare(tmpChanged[a], tmpOld[b]) < 0) {
        children[j++] = tmpChanged[a++];
      } else {
        children[j++] = tmpOld[b++];
      }
    }
    while (a < tmpChanged.length) {
      children[j++] = tmpChanged[a++];
    }
    while (b < tmpOld.length) {
      children[j++] = tmpOld[b++];
    }
    
    tmpChanged.length = 0;
    tmpOld.length = 0;
  }
}
```

Concat with this example to test it in pixi-examples:

```js
var app = new PIXI.Application(800, 600, {backgroundColor: 0x1099bb});
document.body.appendChild(app.view);

var texture_green = PIXI.Texture.fromImage('required/assets/bunnies/square_green.png');
var bunnies = new SContainer();
app.stage.addChild(bunnies);
var FRONT = 10000;//FRONT zORder

for (var i = 15; i >=0; i--) {
    var bunny = new PIXI.Sprite(texture_green);
    bunny.width = 50;
    bunny.height = 50;
    bunny.position.set(100 + 20 * i, 100 + 20 * i);
    bunny.anchor.set(0.5);
    bunnies.addChildZ(bunny, bunny.position.y);
    subscribe(bunny);
}

app.ticker.add(() => {
    bunnies.sortChildren();
});

function subscribe(obj) {
    obj.interactive = true;
    obj.on('mousedown', onDragStart)
        .on('touchstart', onDragStart)
        .on('mouseup', onDragEnd)
        .on('mouseupoutside', onDragEnd)
        .on('touchend', onDragEnd)
        .on('touchendoutside', onDragEnd)
        .on('mousemove', onDragMove)
        .on('touchmove', onDragMove);
}

function onDragStart(event) {
    if (!this.dragging) {
        this.data = event.data;
        this.dragging = true;
        this.zOrder = FRONT;

        this.scale.x *= 1.1;
        this.scale.y *= 1.1;
        this.dragPoint = event.data.getLocalPosition(this.parent);
        this.dragPoint.x -= this.x;
        this.dragPoint.y -= this.y;
    }
}

function onDragEnd() {
    if (this.dragging) {
        this.dragging = false;
        this.zOrder = this.position.y;
        this.scale.x /= 1.1;
        this.scale.y /= 1.1;
        // set the interaction data to null
        this.data = null;
    }
}

function onDragMove() {
    if (this.dragging) {
        var newPosition = this.data.getLocalPosition(this.parent);
        this.x = newPosition.x - this.dragPoint.x;
        this.y = newPosition.y - this.dragPoint.y;
    }
}
```

## Hipster bring-to-front

Use this one if you like ES6 and modern features and don't care about creating one extra function context per call,

```js
//moves an item in an array to either the front or back
export const PopTo = (isFront:boolean) => items => item => {
    const copy = items.concat();
    const ret = copy.splice(copy.indexOf(item), 1);

    return (isFront) ? copy.concat(ret) : ret.concat(copy);
}
export const PopToFront = PopTo(true);
export const PopToBack = PopTo(false);


//move item to back
this.children = PopToBack (this.children) (target)
//move item to front
this.children = PopToFront (this.children) (target)
```

