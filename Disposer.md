# Disposer  
객체의 dispose를 담당하는 메니저클래스  
GameObject가 dispose를 하게되면 자기자신을 Disposer클래스에 등록하게되며 다음프레임이 시작될 때 해당 GameObject는 정지됩니다.  
  
## 변수  
해당 클래스는 외부에서 접근할 수 있는 변수가 없습니다.  
  
## 함수  
### requestDisposal(target:GameObject):void  
인자로 입력받은 GameObject를 Disposer에 등록시켜 다음프레임이 시작될 때 해당 객체를 제거합니다.  
GameObject의 dispose함수를 실행시키게 될 경우 GameObject가 이 함수를 호출하며 자기자신을 등록시키게 됩니다.  
  
### disposeObjects():void  
Disposer에 등록되어있는 GameObject에 대해서 dispose를 실행합니다.  
이 함수는 프레임이 시작될 때 마다 호출이 되며, 사용자가 원하는 시점에 호출하는 것도 가능합니다.  