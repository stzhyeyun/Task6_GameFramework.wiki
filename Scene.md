# Scene  
GameObject클래스를 상속받아 만들어진 클래스  
Scene클래스는 GameObject에서 추가로 Key값과 data값을 가지고 있습니다.  
data는 SceneManager에서 씬의 전환 시 넘겨주는 값이며 사용자가 직접 정하는 것도 가능합니다.  
  
## 변수  
key : 씬의key값을 가지고있으며 해당 변수를 통하여 씬은 하나의 고유한 씬이 됩니다.  
data : 씬이 변경될 때 넘겨주는 데이터를 가지고있는 변수  
  
## 함수  
### setRenderData(renderPainter:Painter):void  
씬의 하위에 있는 모든 GameObject의 렌더링에 대한 정보들을 계산합니다.  