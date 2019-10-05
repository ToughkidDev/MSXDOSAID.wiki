Welcome to the MSXDOSAID wiki!



MSXDOS-AID2에 대하여 ...
 
- 모니터프로그램이 기본적으로 장착된 SPC-1000을 사용해 보신 분들이나,  
오래전 MSX에서 코딩해보신 분이라면, 
MSXDOS-AID2는 아마도  익숙하실 '모니터프로그램'의 MSX-DOS환경용 개발툴입니다. 

- MSXDOS-AID2라는 이름에서 감 잡으셨겠지만, 
이것은 예전 기본 베이직모드에서의 개발 필수품이라 할 수 있었던 
당대 최고의 모니터인 ASCII사의 MSX-AID를 MSX-DOS환경에서 좀더 확장된 용도로 사용하도록 만든 
모니터 프로그램입니다. 

<a data-flickr-embed="true" href="https://www.flickr.com/photos/moonsun/10779743253/in/photolist-hqz17i-hqw2bZ-hquWs2-hqsTb9-hqsT21-hpRUHe-hiPqS4-gMqRCV-gMqN4u-gMqRDB-gMqMX7-gMqMsu-gMqMNj-gMqMDm-gMqRD6-gMqRui-gMqMDG-gMqRuP-gMqyPo-gMrsLt-gMqyXE-gMqDwa-gMqDvP-gMqDmv-gMrt16-gMrsZK-hqEYhz-2gHLatU-2gHLaqs-2gHKrPf-2gHKrLe-2gHKrNd-2gHLasg-g8zXPk-g2127D-fQEKci-fNyYXU-fLR5He-fM8F2N-fLR5hM-fM7upS-fLPVpR-fM7vTE-fLPVX4-fM7vvd-fLPWDz-fLPVdV-fLPVLx-fM7vG7-fLPVAX" title="스크린샷 2013-11-11 00.41.13"><img src="https://live.staticflickr.com/7397/10779743253_d8bb970432_o.png" width="814" height="352" alt="스크린샷 2013-11-11 00.41.13"></a><div><br></div><div><br></div><div><img id="se_object_1570249869168" src="https://blogfiles.pstatic.net/20140320_136/msxanadian_1395267987584R26vW_JPEG/MsxMagazine198610.pdf_-_Adobe_Reader_2014-03-18_%BF%C0%C0%FC_124055.bmp.jpg" class="__se_object" s_type="attachment" s_subtype="photo" style="width: 740px; height: 537px; border: 3px solid rgb(0, 0, 0); rwidth:740px; rheight:537px;" width="740" height="537" border="3" imgqe="true" jsonvalue="%7B%7D" rwidth="740px" rheight="537px"><br style="clear:both;"><br style="clear:both;"><img id="se_object_1570249875796" src="https://blogfiles.pstatic.net/20140320_262/msxanadian_1395267987860t4Idr_JPEG/MsxMagazine198612.pdf_-_Adobe_Reader_2014-03-18_%BF%C0%C0%FC_124518.bmp.jpg" class="__se_object" s_type="attachment" s_subtype="photo" style="width: 740px; height: 591px; border: 3px solid rgb(0, 0, 0); rwidth:740px; rheight:591px;" width="740" height="591" border="3" imgqe="true" jsonvalue="%7B%7D" rwidth="740px" rheight="591px"><br style="clear:both;"><br style="clear:both;"><img id="se_object_1570249887881" src="https://blogfiles.pstatic.net/20140320_222/msxanadian_1395267988239ePVFS_JPEG/MsxMagazine198703.pdf_-_Adobe_Reader_2014-03-18_%BF%C0%C0%FC_125003.bmp.jpg" class="__se_object" s_type="attachment" s_subtype="photo" style="width: 740px; height: 961px; border: 3px solid rgb(0, 0, 0); rwidth:740px; rheight:961px;" width="740" height="961" border="3" imgqe="true" jsonvalue="%7B%7D" rwidth="740px" rheight="961px"><br style="clear:both;"><br style="clear:both;"><img id="se_object_1570249904270" src="https://blogfiles.pstatic.net/20140320_91/msxanadian_1395267988590qCllX_JPEG/MsxMagazine198703.pdf_-_Adobe_Reader_2014-03-18_%BF%C0%C0%FC_125014.bmp.jpg" class="__se_object" s_type="attachment" s_subtype="photo" style="width: 740px; height: 953px; border: 3px solid rgb(0, 0, 0); rwidth:740px; rheight:953px;" width="740" height="953" border="3" imgqe="true" jsonvalue="%7B%7D" rwidth="740px" rheight="953px"><br></div><div><span style="font-size: 10pt; line-height: 1.5;"><br></span></div>MSX-DOS환경에서 쓸만한 모니터프로그램에 마땅한 것이 없어, 

MSXAID의 그 사용감을 그대로 계승하고,  
카트릿지슬롯과, 럭셔리박스의 메모리를 작업영역으로 사용하여, 
메가롬카트릿지나,  롬파일의 모니터링을 위해 만들었습니다. 

- 이것이 ASCII사의 MSXAID 모니터의 화면. 

<div style="text-align: center;"><a data-flickr-embed="true" href="https://www.flickr.com/photos/moonsun/10780907793/" title="ASCII MSX-AID Monitor."><img src="https://live.staticflickr.com/5503/10780907793_05d1636bfe_o.jpg" width="542" height="477" alt="ASCII MSX-AID Monitor."></a></div><div><br></div><div><br></div>

저는 MSXDOS-AID2를 주로 각종 파일들의 바이너리 모니터링이나,  롬카트리지의 실시간 모니터링 및 
mglUx나 mglOCM에서의 롬파일 디버깅을 위해 현재 사용하고 있는데요. 

워크에어리어 참조, 슬롯구조에 따른 메모리의 관리, IO포트가 아닌 카트릿지 슬롯 어드레스선을
사용해 하드웨어를 제어하는 케이스 등(SCC, 플래시메모리, 메가스카시. . . 등등) 으로 모니터는 
MSX프로그램개발과, 디버깅에 필수가  아닐까 싶습니다만,   
 결국 카트릿지슬롯의 실시간 메모리모니터링은 개발에 있어서 
사용자에 따라 매우 다양한 용도와, 효과를 얻어낼 수 있는 것이기에, 
 MSXDOS-AID2의 효용성에 대한 설명은 이 정도로 마치도록 합니다. 



----기능 

MSXDOS-AID2는 두가지파일을 포함합니다. 

1. mdaMon.com - MSXDOS-AID2 Monitor 프로그램
MSXDOS-AID2의 중심프로그램인 '모니터'입니다. 

2. ldUx.com   - 럭셔리용 바이너리 로더 프로그램 
럭셔리박스를 가지고 있다면, 모니터링을 위한 바이너리를 
카트릿지 슬롯의 럭셔리박스에 그대로 로딩합니다. 


---- 사용방법

인터페이스 설명 - 


<a data-flickr-embed="true" href="https://www.flickr.com/photos/moonsun/10779161553/" title="MSXDOS-AID2"><img src="https://live.staticflickr.com/5513/10779161553_c3bc385657_o.jpg" width="640" height="563" alt="MSXDOS-AID2"></a><div>

1. 현재 모니터링되고  있는 카트릿지 슬롯입니다. 
2. 현재 어드레스의 메모리 내용을 비트맵 표시합니다. 
3. 카트릿지 슬롯을 제어하고 있는 매퍼 컨트롤 모드를 표시합니다. 
4. 현재 모니터링되고 있는 페이지의 슬롯 정보를 표시합니다. 
   
**SlotID PageMap** : [83-02-02-83] 이라고 표시되어 있는 것은
                     메모리의 페이지 0, 1, 2, 3번이 현재 선택되어져 있는 슬롯번호를 보여줍니다.  

0 0 0 0 0 0 0 0 <br>
7 6 5 4 3 2 1 0 - 7번비트는 슬롯이 확장되어있는지(1) 확장되지 않았는지 (0)
                  3, 2번 비트는 확장 슬롯의 번호  1, 0번 비트는 메인 슬롯 번호입니다. 

따라서 MDAMON이 모니터링하는 페이지는
카트릿지슬롯이 위치한 페이지1, 2와 워크에어리어를 위한 페이지3, 
도스어플이 위치한 페이지0번이 되겠습니다. 
 
5. MDAMON의 각 기능에 접근할 수 있는 펑션키 정보입니다. 

mdaMon.com의 모든 기능으로 접근하는데에는 기본적으로 펑션키를 사용합니다. 
모니터프로그램을 실행하면 아래쪽에 펑션키 대응 명령어가 표시되니 
대응하는 명령의 펑션키를 눌러 주시면 되겠습니다. 

<a data-flickr-embed="true" href="https://www.flickr.com/photos/moonsun/10778950493/" title="MSXDOS-AID2"><img src="https://live.staticflickr.com/3723/10778950493_aec1a8ba9e_o.jpg" width="544" height="479" alt="MSXDOS-AID2"></a>

------------------------------------------------------------------------------------------------


**---- 각 펑션키의 기능들 **

처음 실행시  mdaMon(MSXDOS-AID2 Monitor)는 
카트리지 슬롯 1번을 선택해 4000번지 부터 메모리를 덤프해 보여줍니다. 

<a data-flickr-embed="true" href="https://www.flickr.com/photos/moonsun/10784638875/" title="Function key.  - help sect"><img src="https://live.staticflickr.com/3746/10784638875_7224ac0065_o.jpg" width="534" height="471" alt="Function key.  - help sect"></a>

**ADRES (f1)**: 표시할 메모리 어드레스를 셋팅하실 수 있습니다. 

**EDIT  (f2)**: 메모리에 값을 입력합니다.   
카트릿지슬롯에 일반 롬팩이 장착되어 있다면 의미가 없을 수 있지만, 
메가롬팩이 장착되어 있다면,  카트리지가 가진 속성에 따라 억세스한 값에 의해 뱅크가 체인지 됩니다. 
       
 예를 들어 코나미SCC방식의 롬이 삽입되어 있다면, 
5000~5FFF사이에 값을 입력과 동시에 뱅크체인지가 되는 것을 실시간 
 확인할 수 있습니다. 

아래 영상은 카트릿지 슬롯에 '메탈기어2'를 삽입한 후 
카트릿지 슬롯 메모리에 직접 억세스하여 뱅크체인지하는 영상입니다. 
 
**SAVp#1 (f3)**: PAGE 1 (4000h~7fffh)의 활성화된 슬롯 메모리를 덤프 세이브합니다. 
세이브파일은 루트디렉토리에 PAGE-1.BIN 으로 저장됩니다. 

**SAVp#2 (f4)**: PAGE 2 (8000h~cfffh)의 활성화된 슬롯 메모리를 덤프 세이브합니다. 
세이브파일은 루트디렉토리에 PAGE-2.BIN 으로 저장됩니다. 

**사용 예 (YOUTUBE LINK)**: 
https://youtu.be/M7zjI2TsKjw


만일 카트릿지 슬롯에 '럭셔리박스'가 장착되어 있다면,
        'Mapper mode = [Luxury WRITE]'모드로 진입하여  
        메모리를 풀스크린 에디팅할 수 있도록 합니다. 

아래는 럭셔리박스의 메모리를 직접 수정해 억세스하는 풀스크린 에디팅하는 영상입니다. 



**SLOT1 (f6)** : 현재 모니터링하는 슬롯을 SLOT 1번으로 전환합니다. 

**SLOT2 (f7)** : 현재 모니터링하는 슬롯을 SLOT 2번으로 전환합니다.  
    확장슬롯은 지원하지 않습니다.
 
**BKSEL (f8)** : 이 기능은 위 'EDIT'모드에서 설명드렸듯 메모리 억세스 방식을 
             "Bank select mode"로 선택해 메가롬의 뱅크체인지를 가능하게 합니다.  
**BKWRT (f9)** : 이 기능은 위 'EDIT'모드에서 설명드렸듯 럭셔리박스 장착시  
             풀스크린 에디트를 통해 메모리를 억세스 합니다. 

**EXIT  (f10)**: DOS로 돌아갑니다. 


**[SHIFT]+[CTRL]+[DEL] **: 현재 MDAMON으로 셋팅한 환경을 그대로 유지한 상태로 웜부팅합니다.  

마지막으로 아래는 같이 포함된 바이너리 로더인 ldUx.com으로 롬파일을 럭셔리박스에 업로드한 후 
mdaMon.com으로 모니터링 후  최종적으로 실행하는 모습을 담은 영상입니다.  




----  사용환경 

메인 메모리 64KB이상   MSX-DOS  사용환경의 모든 MSX.  
옵션 - 럭셔리박스 장착시 추가 기능 지원


----  사용 예 (YOUTUBE Links)

- MSX Cartridge(USAS) Monitoring   https://youtu.be/CgguQLj0Am4
- Guardic Power Cheat  https://youtu.be/Gtm_kiY2OwE
- Salamander Invincible Cheat https://youtu.be/lReDUVjKo1I
