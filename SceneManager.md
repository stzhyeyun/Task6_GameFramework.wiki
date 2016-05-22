# SceneManager  
Scene클래스들의 관리 및 Trolling클래스의 currentScene을 결정하는 역할을 담당하니다.  
해당클래스는 인스턴스화 할 수 없습니다.  
  
## 변수  
해당 클래스는 외부에서 접근이 가능한 변수가 없습니다.  
  
## 함수  
### dispose():void  
SceneManager가 가지고있는 모든 Scene들에 대한 정보를 해제해줍니다.  
  
### addScene(sceneClass:Class, key:String):void  
인자로 입력받은 Scene클래스의 객체를 생성한 후 SceneManager에 등록합니다.  
Scene클래스는 SceneManager에 addScene을 통하여 등록이 되지 않으면 씬으로서 사용할 수 없습니다.  
key값을 같이 입력받게되며, SceneManager에 이미 해당 key값으로 등록된 씬이 있다면 해당 씬은 등록되지 않으며 함수는 실패합니다.  
  
### deleteScene(key:String):void  
인자로 입력받은 key값에 해당하는 Scene이 존재한다면 해당 Scene을 제거합니다.  
  
### switchScene(key:String, data:Object = null):void  
Trolling의 currentScene을 입력받은 key값에 해당하는 씬으로 변경합니다.  
이 때 인자 중 data를 통하여 변경되는 씬으로 데이터를 넘겨줄 수 있습니다. 
변경되기전의 씬은 dispose되며 모든 메모리를 반환합니다.   
key값에 해당하는 씬이 없는 경우 함수는 실패합니다.  
  
### goScene(key:String, data:Object = null):void  
Trolling의 currentScene을 입력받은 key값에 해당하는 씬으로 변경합니다.  
이 때 인자 중 data를 통하여 변경되는 씬으로 데이터를 넘겨줄 수 있습니다.  
변경되기전의 씬은 백터배열에 저장되며 정보를 유지하여 가지고 있게 됩니다.  
key값에 해당하는 씬이 없는 경우 함수는 실패합니다.  
  
### outScene(data:Object = null):void  
Trolling의 currentScene을 가장 최근에 백터배열에 등록된 씬으로 변경해줍니다.  
이 때 인자 중 data를 통하여 변경되는 씬으로 데이터를 넘겨줄 수 있습니다.  
변경되기전의 씬은 dispose되며 모든 메모리를 반환합니다.  
백터배열에 등록된 씬이 없을 경우 함수는 실패합니다.  
  
### restartScene(sceneClass:Class, key:String, data:Object = null):void  
현제 currentScene으로 등록되어있는 씬을 제거하며 즉시 currentScene을 인자로 입력받은 Scene클래스로 변경합니다.  


