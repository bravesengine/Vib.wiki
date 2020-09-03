# 활용 기능
  * 컨트롤러 연결 및 데이터 전송  

      컨트롤러는 좌와 우를 구분하며 콘트롤 패드는 따로 분리하여 적용, 선택하는 방식에 따라 터치 컨트롤러 좌, 우가 분리 혹은 결합되어 동작하며, 더불어서 콘트롤 패드 또한 같이 동작하도록 관련 동작 데이터 전송을 실행함하도록 하였다.  


  * 에디터 툴과 콘트롤러의 연동  

       본 툴이 컨트롤러를 인식하기 위해서는 HMD와의 통신이 기본적으로 필요하다. 이를 위해 HMD를 머리에 써야한다. 이 상황을 프로그램적으로 회피하고 싶었으나(turn off proximity sensor) 확실한 솔루션을 찾지 못한 상황이다. 현재로서는 HMD를 머리에 쓰지 않는 대신 HMD의 센서 부분을 가려서 마치 머리에 쓰고 있는 것으로 착각하게 만드는 것이 최선이라 판단한다.  


  
------------------------
# Advanced usage
  * Controller connection and sending data
     The controller separates the left and right sides, and the control pads are also separated and applied separately.  Based on user selection, the touch controller’s left and right are operated separately or in combination and also the control pads are operated to transmit related operation data to operate together. 

   * Connection between Editor tools and Controllers
 For controller connection with editor, controller need to paired with HMD. HMD will be activated when HMD set on user’s head. We are trying to bypass this step with programming way(turn off proximity sensor), but we didn’t find a solution yet. Currently, we uses an alternative way to hide sensor with cloth or paper.

