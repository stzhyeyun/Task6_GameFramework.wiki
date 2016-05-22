# Disposer  
객체의 dispose를 담당하는 메니저클래스  
GameObject가 dispose를 하게되면 자기자신을 Disposer클래스에 등록하게되며 다음프레임이 시작될 때 해당 GameObject는 정지됩니다.  
  
## 변수  
해당 클래스는 외부에서 접근할 수 있는 변수가 없습니다.  
  
## 함수  
### requestDisposal(target:GameObject):void  
