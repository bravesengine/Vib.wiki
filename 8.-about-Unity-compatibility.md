본 진동 엔진 툴을 통해 생성되어 나오는 json 파일은 유니티에서 곧장 활용 가능합니다. 유니티에서의 활용을 테스트 하려면

UnityConverter 폴더 내의 압축 파일을 풀고 설치를 하면 됩니다. 본 파일은 유니티용 프로젝트로 구성되어 있습니다.

Scene파일을 불러들인 후 Run을 실행해 주시기 바랍니다. 

사용하는 코드 샘플은

  OVRHaptics.channel.Mix(VibManager.vibDictionary[KeyName]);

     private void TestVibration()
     {
           OVRHaptics.RightChannel.Mix(VibManafer.vibDictionary[selectedKey]);  
           OVRHaptics.LeftChannel.Mix(VibManafer.vibDictionary[selectedKey]);  
      }