# BatchData  
렌더링 시 동시에 드로우가 되어야할 삼각형들에 대한 정보들을 가지고있는 클래스입니다.  
Trolling프레임워크에서는 각 오브젝트의 Texture를 기준으로 draw가 동시에 되어야할 객체들을 결정하며  
그에 따라서 AtlasTexture를 통하여 여러 Texture를 하나의 Texture에 합쳐서 사용하여 drawCall을 줄이는 것을 권장합니다.  
  
## 변수  
batchTriangles : 동시에 그려져야 할 삼각형들을 가지고있는 백터배열  
batchVertex : batchTriangles를 통하여 계산된 동시에 그려져야 할 정점들을 가지고있는 백터배열  
batchIndex : batchTriangles를 통하여 계산된 동시에 그려져야할 삼각형들을 이루고 있는 정점들을 가지고있는 백터배열  
triangleNum : batchTriangles를 통하여 계산된 동시에 그려져야할 삼각형의 개수를 가지고있는 정수  
batchTexture : 동시에 그려지는 삼각형들의 AtlasTexture  
  
## 함수  
### calculVertex():void  
batchTriangles를 토대로 batchVertex, batchIndex및 triangleNum을 정합니다.  
