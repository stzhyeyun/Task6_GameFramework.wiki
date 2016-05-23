(작성중)

# Animator 클래스
__public class Animator extends DisplayComponent__


## 변수
currentState : 
  
## 함수
### public override function dispose():void

### public override function set isActive(value:Boolean):void

### public override function getRenderingResource():Texture

### public function addState(state:State):void

### public function removeState(stateName:String):void

### public function getState(name:String):State

### public function setState(name:String, editedState:State):void

### public function transition(nextStateName:String):void

### public function freeze(freeze:Boolean):void

### public function get currentState():String
