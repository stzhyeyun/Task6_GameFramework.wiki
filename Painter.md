# Painter  
렌더링에 대한 정보들을 가지고 있으며 렌더링 연산을 담당하는 클래스  
  
## 변수  
context : 현재 Trolling프레임워크가 가ㅣ고있는 context  
viewPort : 뷰포트의 크기를 가지고있는 Rectangle변수  
batchDatas : 한프레임에 그려지는 BatchData들을 담고있는 백터배열  
currentBatchData : 렌더링데이터를 계산할 때 현제 계산되고있는 BatchData를 나타내는 변수  
colliderRenderData : Collider의 충돌범위를 따로 렌더링할 때 사용되는 데이터(현재 사용하지 않습니다.)  
  
alpha : 페인터가 렌더링데이터를 계산하는 중 현재 띄고있는 alpha블랜드의 값  
matrix3d : 페인터가 렌더링데이터를 계산하는 중 현재 까지의 Matrix3D상태를 저장하고있는 변수  
program : 페인터가 렌더링에서 사용할 Program을 가지고있는 변수(Trolling프레임워크에서는 사용자가 변경하기전에는 기본값의 Program이 사용됩니다.)  
  
stateStack : RenderState들을 담고있는 백터배열 이 배열을 통해서 pushState 및 popState를 합니다.  
  
  
## 함수  
### pushState():void  
Painter의 현재 matrix와 alpha값을 RenderData에 저장하여 stateStack에 담습니다.  
  
### popState():void  
stateStack의 최상단에 있는 RenderState를 꺼내와 Painter의 현재 matrix와 alpha값을 해당 값으로 변경합니다.  
  
### initPainter(resultFunc:Function):void  
stage3D의 context3D의 생성을 요청합니다. 생성이 완료되면 context3D를 설정한 후 인자로받은 resultFunc을 실행합니다.  
  
### configureBackBuffer(stageRectangle:Rectangle, antiAlias:Boolean = true):void  
context의 backBuffer를 설정하며 은면제거를 설정합니다.  
이 때 stage3D의 x,y값을 stageRectangle의 x,y값으로 변경해 주며 viewPort를 설정합니다.  
  
### batchDraw():void  
계산되어진 BatchData들을 이용하여 렌더링을 실시합니다.  
이 때 Trolling의 statsVisible이 true이면 statsDisplay도 렌더링합니다.  
  
### present():void  
현재까지 렌더링된 상태를 화면에 표시합니다.  
