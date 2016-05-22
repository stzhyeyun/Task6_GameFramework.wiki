# GameObject 클래스
객체를 이루기위한 가장 작은 단위로 사용  
GameObject는 트리구조를 가지게되며 부모와 자식간의 관계 표현을 통하여 랜더링순서 및 게임상에서의 물체를 표현이 가능  
GameObject트리구조에서 항상 최상단의 Root노드는 GameObject를 상속받아서 만들어진 Scene클래스여야 합니다.  

## 변수
parent : 부모객체를 가리키는 GameObejct, 최초생성시 null값을 가집니다.  
components : GameObject의 특성을 나타내는 Component클래스를 가지고있는 Dictionary(키값은 CompnentType에서 확인가능)  
children : 자식객체를 가지고있는 Vector, 자식이 추가되면 해당 Vector에 하나씩 push됩니다.  
  
x : GameObject가 부모객체에서 가지는 x값.  
y : GameObject가 부모객체에서 가지는 y값.  
z : GameObject가 부모객체에서 가지는 z값.  
pivot : GameObject의 중심점입니다. 중심점은 PivotType에 존재하는 TOP_LEFT와 CENTER, 두 종류가 있습니다.  
width : GameObject의 길이.  
height : GameObject의 높이.  
scaleX : GameObject의 가로 비율.  
scaleY : GameObject의 세로 비율.  
rotate : GameObject의 회전각(반시계방향으로 회전합니다.)  
name : GameObject의 키값으로 사용될 수 있는 이름.  
red : GameObject에 블랜딩되는 red칼라값.  
green : GameObject에 블랜딩되는 green칼라값.  
blue : GameObject에 블랜딩되는 blue칼라값.  
alpha : GameObject가 부모객체에서 가지는 alpha블랜드의 값.  

tage : GameObject들을 하나의 범주로 묶어줄때 사용하는 문자열, 같은 tag의 GameObject들은 그 특성이 유사하다고 할 수 있음.  
  
active : GameObject가 enterframe및 각종 연산에서 취급되는지 유무를 판별하게되는 Boolean변수.  
visable : GameObject의 랜더링의 유무를 판별하는 Boolean변수.  
colliderRender : GameObject의 components중 Collider가 존재한다면 해당 Collider의 범위를 랜더링할지를 정하는 Boolean변수.(현제는 삭제)  
  
## 함수
### addComonent(component:Component):void  
component를 Dictionary인 components에 추가합니다.  
Dictionary에 이미 같은 키값의 component가 있다면(해당 Type의 component가 이미 GameObject에 추가되어있다면) 추가되지않습니다.  
  
### removeComponent(componentType:String):void  
삭제시킬 컴포넌트의 타입을 인자로 받고 해당 타입의 컴포넌트가 있을 경우 삭제시켜줍니다.  
  
### addChild(child:GameObject):void  
GameObject를 인자로 받으며, 오브젝트간의 트루구조를 형성할 수 있습니다.  
이 때 child의 parent값이 이미 존재한다면(다른 객체의 자식으로 추가되어있다면) 해당 parent의 자식에서 제외시킵니다.  
  
### addChildAt(child:GameObject, index:uint):void  
GameObject와 정수를 인자로 받아옵니다.  
child를 Vector의 길이가 index보다 길다면 해당 위치에 child를 추가시킵니다.  
  
### setChildProperty(child:GameObject, index:uint):void  
GameObject와 정수를 인자로 받아옵니다.  
Vector의 길이가 index보다 길고 child가 Vector안에 존재한다면 해당위치로 child를 이동시킵니다.  
  
### switchChildsProperty(child1:GameObject, child2:GameObject):void  
GameObject 두개를 인자로 받아옵니다.  
받아온 두개의 GameObject가 모두 Vector에 들어가 있을 경우 Vector에서 두 GameObject의 위치를 교체합니다.  
  
### getChildIndex(child:GameObject):int  
인자로 받은 GameObject가 children(Vector)에서 가지는 인덱스 값을 반환합니다.  
인자로 받은 GameObject가 Vector에 존재하지 않는 경우 -1이 반환됩니다.  
  
### getChild(index:uint):GameObject  
children(Vector)에서 인자로받은 index값에 존재하는 GameObject를 반환합니다.  
index의 값이 children(Vecotr)의 길이보다 크다면 null값이 반환됩니다.  
  
### removeChildAt(index:uint):void  
정수값을 인자로 받아오며 Vector의 길이가 index보다 길다면 해당 위치의 child를 제거합니다.  
  
### removeChild(child:GameObject):void  
GameObject를 인자로 받아오며 해당 객체가 Vector안에 있다면 제거합니다.   
  
### removeChildren():void  
객체가 가지고있는 모든 자식 객체들을 Vector에서 제거합니다.  
  
### removeFromParent():void  
parent의 Vector에서 해당객체(this)를 제거합니다.  
  
### dispose():void  
이 GameObject를 정지시킵니다.(이 때 이벤트 리스너를 반드시 미리 제거해주시기 바랍니다.)  
dispose방법은 Disposer에 자신을 등록시키며, Disposer는 다음 프레임 시작 전에 등록된 모든 객체를 제거하게됩니다.   
  
### transition(nextStateName:String):void  
GameObject가 가진 Component중에서 애니메이터에게 지정 상태로 전이하도록 합니다.  
(혜윤님, 혹시 이 함수를 Animator클래스의 함수로 변경할 수 있나요??)  
  
### findClickedGameObject(point:Point):GameObject  
인자로 입력받은 Point에서 가장 위쪽에 있는 GameObject를 찾아냅니다.  
  
### getRectangle():Rectangle  
객체의 x,y,width,height값을 가지는 Rectangle을 반환합니다.  
  
### getGlobalRect():Rectangle  
객체가 전체좌표에서 가지게되는 사각형을 가지는 Rectangle을 반환합니다.  
  
### getGlobalPoint():Point  
객체가 전체좌표에서 가지게되는 x,y값을 가지는 Point를 반환합니다.  
  
### getBound():Rectangle  
해당 객체와 children까지 포함한 범위를 가지는 Rectangle을 반환합니다.  
  
### getGlobalScaleX():Number  
객체의 scaleX값을 반환합니다.(이 때 부모의 scaleX값까지 모두 계산되어 반환됩니다.)  
  
### getGlobalScaleY():Number  
객체의 scaleY값을 반환합니다.(이 때 부모의 scaleY값까지 모두 계산되어 반환됩니다.)  
  
### blendColor(red:Number, green:Number, blue:Number):void  
GameObject에 븐랜딩 될 색상을 결정합니다.  
