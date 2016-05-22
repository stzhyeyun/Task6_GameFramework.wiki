# TrollingEvent  
Flash의 Event클래스를 상속받아서 만들어진 클래스  
생성 시 인자중에 data를 통해 이벤트와 함께 데이터를 같이 날려줄 수 있습니다.  
  
## 변수  
START_SCENE : 씬이 시작될 때 발생하는 이벤트  
END_SCENE : 씬이 종료될 때 발생하는 이벤트  
COLLIDE : 콜라이더가 충돌되면 발생하는 이벤트  
ENTER_FRAME : 프레임이 변경되면 발생하는 이벤트  
TOUCH_BEGAN : 터치의 시작시점에 발생하는 이벤트  
TOUCH_END : 터치가 끝나는 시점에 발생하는 이벤트  
TOUCH_HOVER : TOUCH_BEGAN이 발생한 후 TOUCH_END가 되기 전까지 지속적으로 발생하는 이벤트  
TOUCH_MOVED : 터치포인트가 TOUCH_HOVER상태에서 이동될 때마다 발생하는 이벤트  
TOUCH_OUT : 터치포인트가 TOUCH_HOVER중인 객체에서 다른 객체로 이동된 경우 기존에 HOVER되어있던 객체에 발생하는 이벤트  
TOUCH_IN : 터치포인트가 TOUCH_HOVER중인 객체에서 다른 객체로 이동된 경우 새롭게 HOVER되는 객체에 발생하는 이벤트  
  
data : 이벤트가 발생하면서 같이 넘겨주는 데이터값  