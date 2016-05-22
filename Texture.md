# Texture  
Flash의 Texture와는 별개로 Trolling프레임워크에서 사용하는 Texture입니다.  
context에 등록되어있는 Flash의 texture를 가지면서 width와 height를 사용하여 u,v값을 설정합니다.  
  
## 변수  
width : Texture의 길이  
height : Texture의 높이  
ux : Texture가 nativeTexture에서 가지는 u,v좌표의 왼쪽위의 u값  
uy : Texture가 nativeTexture에서 가지는 u,v좌표의 왼쪽위의 v값  
u : Texture가 nativeTexture에서 가지는 u,v좌표의 오른쪽아래의 u값  
v : Texture가 nativeTexture에서 가지는 u,v좌표의 오른쪽아래의 v값  
  
nativeTexture : context에 등록되어있는 flash의 texture  
  
  
## 함수  
### setFromBitmap(bitmap:Bitmap):void  
Texture를 인자로 입력받은 Bitmap을 이용하여 구성합니다.  
  
### setFromTexture(parentTexture:Texture, position:Rectangle):void  
Texture를 인자로 입력받은 position(Rectangle)을 이용하여 parentTexture에서 필요한 부분을 정의합니다.  