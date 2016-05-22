# Trolling
FrameWorke의 코어부분.  
생성인자로 stage와 viewPort, fullScreen, stage3D를 받습니다.  
stage이외의 인자들은 입력하지않을 경우 stage에 맞춰서 생성됩니다.  
코어는 한번에 하나의 객체만 생성 및 관리할 수 있으며 이 객체에 접근하려는 경우는 Trolling.current로 접근해야합니다.  
  
## 변수  
current : 현재 Trolling코어의 객체를 가리킵니다.  
currentScene : SceneManager에 의해 현재 선택되어져 있는 Scene을 가리킵니다. currentScene이외의 Scene들은 브로드캐스트이벤트 및 렌더링에서 제외되며 활동이 정지되어 있는 상태가 됩니다.  
viewPort : 렌더링하기위한 뷰포트의 크기를 가지는 Rectangle변수  
painter : 렌더링에서 사용되어지는 Painter클래스의 객체입니다.  
drawCall : 프레임마다 렌더링 시 호출되는 draw횟수를 가지는 변수. 프레임마다 다른 값을 가집니다.  
statsVisible : Trolling프레임워크의 drawCall 및 사용중인 메모리양을 화면에 표시할 지 여부를 결정하는 Boolean변수(해당 변수는 Trolling프레임워크를 객체화 하기 전에 정의해야합니다.)  
