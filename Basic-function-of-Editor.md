# 기본 기능 설명
  *  데이터 복사, 붙이기, 지우기  
       일반 편집 기능과 동일한 형태를 유지. 화면에 선택되는 진동 형태에 따라 다르게 동작하도록 편집룰을 지정함. 데이터를 붙여넣거나 잘라낼 경우 확대된 화면의 위치가 달라지는 문제가 있으나, 현재 사용하고 있는 확대 사이즈를 그대로 유지하는 방식을 사용  



  * 진폭과 진동 변경  
     화살표 키를 사용하여 진동의 크기를 변경하고 Hz를 변동하도록 함. 진동의 크기는 선택된 칸의 크기에 따라 변동되는 속도 차이가 있으나(연산 시간에 의한) 이 부분은 전체 그래픽 표현에 가장 적절하다 판단하여 그대로 활용 함. Hz변경의 경우 한 틱씩 밀려다 당겨졌다 하는 구성을 사용하므로 화면의 움직임이 약간 거칠게 느껴질 수도 있으나, 사용상에 가장 합리적임  


  * 데이터 되돌리기  
     실행되었던 데이터를 되돌리기 위해 각 데이터 값을 버퍼에 저장하도록 함. 수정의 편의를 위해 각 시퀜스별로 진행했던 행동을 기억할 수 있는 히스토리 기능을 삽입. 메모리가 허용하는 최대의 범위에서 행동에 대한 히스토리를 파악하고 되돌리기, 불러오기, 수정하기 등이 가능함.  


   *  진동 재생 및 연결 재생  
      화면에 그려진 사인 곡선은 화면상에는 그래프로 존재하나 시스템 상에는 진동을 위해 필요한 진동 텍스트 데이터로 변환되어 있음. 진동값 재생을 누르면 텍스트 데이터로 변환된 값을 HMD에서 터치 컨트롤러로 전송시켜 진동을 일으키도록 함. 진동 데이터 전송 전, 사용자가 선택한 컨트롤러 상태 파악 시퀀스가 실행되며 활성화되어 있는 기기에 진동이 있어남.
본 기기는 1회 전송에 0.8초에 해당하는 데이터만을 포함하고 있음. 0.8초 이상 크기의 데이터를 재생시키고자 할 경우 데이터를 0.8초 단위로 나누어 빠르게 버퍼값을 변경시켜가며 전송>로딩>플레이 하는 단계가 필요함. 본 단계 관련된 시퀀스는 주어진 데이터가 로드되자마자 판단하도록 설계하여 로딩 중 오류가 없도록 구성함.  

  

   *  데이터 확대, 축소  
       화면에 표현되는 사인파는 만들고자 하는 파형의 개발 편의를 위해 확대, 축소가 수월해야만 함. 마우스 휠을 통해 빠르게 확대, 축소가 가능하도록 기능을 개발하였으며 확장된 화면을 빠르게 탐험하기 위해 좌우 스크롤바 기능을 화면 상단에 배치함.  

  

   *  저장 기본 데이터  
       완성된 진동 데이터 값은 화면에 보이는 사인파 형태의 모습과 실질적으로 사용되는 진동 숫자 데이터로 볼 수 있음. 편의를 위해 사인파와 진동 데이터관련 테스트 값이 같이 포함된 json 파일을 개발하였으며, 사용자는 이 파일을 통해 수월하게 진동 데이터 값을 추출하고 본인이 개발하는 프로젝트에 본 진동 데이터를 적용할 수 있음.  

  
--------------------------------------------------

# Basic function of Editor

  * Copy/Paste/Delete Data  
     Uses the same function as normal editing functions. Based on selected location on screen, this function can be executed differently. When pasting or cutting data, there is a problem that the position of the enlarged screen changes, but the method of maintaining the enlarged size currently used is used. 

   * Edit Amplitude and Hz  
      Use the arrow keys to change the magnitude of the amplitude and allow the Hz to change. The size of the vibration varies depending on the size of the selected column (because of the calculation time), but this will be best way to be the most appropriate for the overall graphic expression and is used as it is. In case of Hz change, the movement of the screen may feel a bit rough because it uses a configuration that is pushed and pulled one by one, but it is most reasonable in use.  


   * Revert Data  
       Each data value is stored in a buffer to restore. For the convenience of modification, a history function is inserted to remember the actions performed for each sequence. It is possible to grasp the history of actions and restore, recall, and modify the history to the maximum extent allowed by the memory.  


   * Play Vibration data and repeat function  
        The sine curve drawn on the screen exists as a graph on the screen, but it is converted into vibration text data necessary for vibration on the system. When the vibration value is played, the value converted to text data is transmitted from the HMD to the touch controller to cause vibration. Before the vibration data is transmitted, the sequence of grasping the controller status selected by the user is executed and there is vibration in the active device.
This device contains only 0.8 seconds of data per transmission. If you want to play data larger than 0.8 seconds, you need to divide the data into 0.8 seconds and quickly change the buffer value, and then transfer>loading>play. The sequence related to this step is designed to judge as soon as the given data is loaded, so that there is no error during loading.
e. Zoom in/out Vibration data graph
The sine wave expressed on the screen should be easy to enlarge and reduce for the convenience of developing the waveform to be created. We have developed a function that allows you to quickly zoom in and out through the mouse wheel, and the left and right scroll bars are placed at the top of the screen to quickly explore the expanded screen.

   * Saving default data  
       The completed vibration data value can be viewed as the sine wave shape shown on the screen and the vibration data value used. For convenience, we developed a json file that contains test values related to sine waves and vibration data, and users can easily extract vibration data values and apply this vibration data to their own projects through this file.
