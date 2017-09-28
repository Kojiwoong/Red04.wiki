# 목차 #
1. 오픈소스 프로그래밍 언어 go
2. 오픈소스 소프트웨어 R
2-1. R의 장단점 및 특징
3. 파이썬  
3-1.파이썬으로 작성된 자유-오픈 소스 소프트웨어  
3-2.파이썬 성공사례
4. 오픈소스 공유 사이트
  




##  오픈소스 프로그래밍 언어 go ##


![3](data:image/png;base64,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)
구글이 개발한 오픈소스 프로그래밍 언어 '고'(Go)는 불과 5년 만에 커다란 성과를 거뒀다. 가볍고, 빠르게 컴파일링 할 수 있는 고는 등장 이후 얼리어답터(Early adopter)들로부터 큰 관심을 받았다. 간편히 동시에 애플리케이션을 프로그래밍해 (클라우드로) 배포할 수 있는 풍부한 라이브러리와 추상화 때문이었다.

그러나 프로그램 언어의 성공을 결정하는 진짜 척도는 개발자들이 이를 이용해 추진하는 프로젝트다. 고는 개발자 세계에서 자바(Java), 파이톤(Python), C/C++같은 입지를 갖고 있지 않다. 그러나 그 강점과 이익을 입증하는 프로젝트 기반을 쌓아가고 있다.

다음은 고를 이용하고 있으며, 이미 반향을 불러일으키거나 그럴 가능성이 높은 프로젝트 10가지다. 상당수는 다른 프로젝트를 기반으로 하고 있는 등 서로 관련이 있다. 여기에서 소개하는 프로젝트들은 깃허브(GitHub)에서 정보를 찾을 수 있다. 고가 실제 어떻게 활용되고 있는지 쉽게 확인할 수 있다는 의미다.  


## 오픈소스 소프트웨어 R ##
R 프로그래밍 언어(줄여서 R)는 통계 계산과 그래픽을 위한 프로그래밍 언어이자 소프트웨어 환경이다. 뉴질랜드 오클랜드 대학의 로버트 젠틀맨(Robert Gentleman)과 로스 이하카(Ross Ihaka)에 의해 시작되어 현재는 R 코어 팀이 개발하고 있다. R은 GPL 하에 배포되는 S 프로그래밍 언어의 구현으로 GNU S라고도 한다. R은 통계 소프트웨어 개발과 자료 분석에 널리 사용되고 있으며, 패키지 개발이 용이하여 통계학자들 사이에서 통계 소프트웨어 개발에 많이 쓰이고 있다.
소개
R의 문법과 통계처리 부분은 AT&T 벨 연구소가 개발했던 S를 참고했고, 데이터 처리부분은 스킴으로부터 영향을 받았다.
R은 다양한 통계 기법과 수치 해석 기법을 지원한다. R은 사용자가 제작한 패키지를 추가하여 기능을 확장할 수 있다. 핵심적인 패키지는 R과 함께 설치되며, CRAN(the Comprehensive R Archive Network)을 통해 2016년 현재 10,300개 이상의 패키지를 내려 받을 수 있다.
R의 또다른 강점은 그래픽 기능으로 수학 기호를 포함할 수 있는 출판물 수준의 그래프를 제공하는 것이다.
R은 통계 계산과 소프트웨어 개발을 위한 환경이 필요한 통계학자와 연구자들 뿐만 아니라, 행렬 계산을 위한 도구로서도 사용될 수 있으며 이 부분에서 GNU Octave나 MATLAB에 견줄 만한 결과를 보여준다.
R은 윈도, 맥 OS 및 리눅스를 포함한 UNIX 플랫폼에서 이용 가능하다.


## R의 장단점 및 특징 ##
R의 강력한 패키지 생태계와 도표 작성의 이점
패키지 생태계도 R의 장점 중 하나다. 애덤스는 “패키지 생태계의 광활함은 단연 R의 가장 큰 장점 중 하나다. 어떤 통계 기법을 사용하든 그에 맞는 R 패키지가 이미 나와 있다고 보면 된다”고 말했다.

펭은 “통계학자를 위해 내장된 기능이 아주 많다”면서, “R은 확장 가능하고 개발자에게 데이터 분석을 위한 자체 도구와 방법을 만들 수 있는 풍부한 기능을 제공한다. 시간이 지나면서 생명과학이나 인문학 등 다른 분야에서 R 언어로 유입된 사람도 많아졌다”고 말했다.

펭은 허락을 구할 필요 없이 원하는 대로 확장할 수 있다는 점도 강조했다. 실제로 펭은 몇 년 전 R의 사용 조건이 큰 도움이 됐다고 회상하며 “처음 R이 나왔을 때 가장 큰 장점은 자유 소프트웨어라는 점이었다. 소스 코드를 비롯한 모든 요소를 볼 수 있었다”고 말했다.

애덤스는 R의 모든 그래픽 및 도표 기능에 대해 “타의 추종을 불허한다”면서 “데이터 조작과 플롯을 위한 dplyr, ggplot2 패키지 덕분에 작업이 더 편해졌다”고 말했다.
애덤스는 기계 학습 분야에서 R의 가장 큰 장점은 학계와의 강력한 연계에 있다면서 “이 분야의 연구를 새로 시작한다면 처음부터 R 패키지를 사용하는 경우가 대부분이다. 이 부분에 있어 R이 가장 앞서 있다. 캐럿(caret) 패키지는 통합 API를 통해 R로 기계 학습을 실행할 수 있는 매우 실용적인 방법을 제공한다”고 말했다. 펭 역시 인기 있는 여러 기계 학습 알고리즘이 R로 구현된다고 말했다.

R의 단점은 보안과 메모리 관리
R에는 장점이 많지만 단점도 있다. 애덤스는 “현재 R의 가장 큰 숙제는 메모리 관리, 속도, 효율성”이라며 “각 분야에서 많은 발전이 이루어졌고 지금도 진행 중이다. 또한 다른 언어를 사용하다 R을 접한 사람들은 R이 까다롭다고 느낄 수 있다”고 말했다.

펭은 R의 기본적인 특성은 1960년대에 만들어진 프로그래밍 언어를 연상시킨다면서 “최초 설계된 시점을 감안하면 R은 오래된 언어”라고 말했다. R 언어는 그 설계 특성상 매우 큰 데이터 집합을 사용한 작업을 수행할 때 문제가 발생할 수 있다. 데이터를 물리적 메모리에 저장해야 하기 때문이다. 다만 펭은 컴퓨터에 장착되는 메모리 용량이 증가함에 따라 이 문제도 과거만큼 심각하진 않다고 덧붙였다.

펭은 R 언어에는 보안과 같은 기능이 내장되어 있지 않다고 지적했다. 또한 R은 웹 브라우저에 내장할 수 없으므로 웹 또는 인터넷 앱에는 사용할 수 없다. 과거에는 웹 보안의 부재로 인해 R을 백엔드 서버로 사용하여 계산을 수행하는 것도 기본적으로는 불가능했다. 다만 아마존 웹 서비스 클라우드 플랫폼에서 가상 컨테이너를 사용하는 등의 기술이 개발되면서 보안 문제는 어느 정도 개선됐다.

펭은 오랫동안 R에는 양방향 참가 활동이 많지 않았다면서 여전히 자바스크립트와 같은 언어를 사용해 이 간극을 메워야 한다고 말했다. 분석 작업은 R로 수행하더라도 분석 결과의 프레젠테이션은 자바스크립트와 같은 다른 언어로 해야 한다는 뜻이다.

R은 고급 프로그래머 전용이 아니다
애덤스와 펭, 두 사람 모두 R을 접근하기 쉬운 언어로 평가한다. 애덤스는 “나는 컴퓨터 과학을 전공하지 않았고 프로그래머가 될 생각도 없었다. 프로그래밍 기초에 대한 지식이 있으면 R을 처음 이용하는데 도움이 되겠지만 필수 요건은 아니다”라고 말했다.

애덤스는 “더 극단적으로 말하면 R이 프로그래머용이라는 말도 정확하지 않다. R은 프로그래밍에 대한 적성에 관계없이 데이터 지향적인 문제를 해결하려는 사람에게 적합한 언어”라고 말했다.  

처리속도
인터프리터 언어라는 이유로 처리속도가 낮다는 평가를 받는 경우가 많다. 그러나 실제로는 S의 상용판인 S-PLUS보다 많은 경우 속도가 빠를 뿐만 아니라, 범용행렬계 언어의 표준과도 같은 MATLAB과 그 파생어인 GNU Octave, Scilab보다도 종합적으로 빠르다는 평가가 있다  

# 데이터 분석가들이 가장 선호하는 언어  
R은 통계 분석을 위해 개발한 언어이자, 소프트웨어 도구입니다. 원래 Bell 연구소에서 만든  ‘S’라는 프로그래밍 언어가 있었는데, 로버트 젠틀맨(Robert Gentleman)과 로스 이하카(Ross Ihaka)라는 사람이 S를 참고해서 누구나 자유롭게 사용할 수 있도록 오픈 소스로 구현한 것이 R입니다(*눈치채셨겠지만 R이라는 이름은 S라는 언어에서 비롯되었고 S라는 이름은 Statistics의 S를 뜻합니다).


●R의 특징 
1. 융통성(Versatility): R은 프로그래밍 언어이기 때문에 패키 지가 미리 프로그램 해 놓은 절차에 제한 받지 않는다. 새 로운 방법을 프로그램 하기가 상대적으로 쉽다.  
2. 대화식(Interactivity): 데이터 분석은 원래 대화식이다. 몇 몇 오래된 통계패키지들은 배치 프로세싱 패러다임이 아 직까지 사용법에 남아있다. R은 한번에 하나의 프로세스를 수행한다. 분석하는 동안 보이는 것에 기초해 변경이 가능 하다.  
3. 호환성(Compatibility): 상업용 소프트웨어 S-Plus와 거의 호환됨.  
4. 평판(Popularity): SAS가 일반영역에서 널리 통용되는 통계 패키지라면 R 이나 S는 통계학 연구자에게 가장 인기 있 고 Finance와 Bioinformatics에 특히 활용도가 높다.  
● 통계분석 소프트웨어로 R을 선택한 이유 1. 검증:북미,유럽,호주등대학정규통계수업에사용되 
는 소프트웨어이다. (Minnesota, Kentucky, Montana, ...) 2. 무료: 자유롭게 배포할 수 있어 사용에 제한이 없다. 



##  파이썬 ## 
파이썬은 오픈소스 언어로서, ‘자비로운 종신독재자(BDFL, Benevolent Dictator for Life)’ 체제 기반운영으로 유명합니다. ‘BDFL’ 이란, 소스코드를 수정하는 최종 권한을 갖거나, 전체적인 개발 방향을 정해주는 사람을 말하는데요. 주로 해당 오픈소스 기술을 처음 만든 창시자가 BDFL을 맡습니다. 다시 말해 누구나 파이썬을 위해 자유롭게 토론하고 소스코드에 기여할 수 있으나, 오픈소스 기술의 방향과 기능을 정하는 최종 결정권자는 BDFL에게 맡기는 것이죠.
(파이썬을 범용 언어라고 할 수 있다면, R은 분석을 위한 통계용 언어입니다)
패들리에 의하면 오픈 소스 개발자는 파이썬이 지원되면 소프트웨어 개발에 비주얼 스튜디오의 이용을 검토할 가능성이 높다고 한다. 그는 콘텐츠 관리 시스템의 「Plone」나 애플리케이션 서버 「Zope」의 개발 프로젝트에 참가하는 오픈 소스 개발자이기도 하다.



##  파이썬으로 작성된 자유-오픈 소스 소프트웨어 ##
![python](http://post.phinf.naver.net/MjAxNzAzMjBfMTMg/MDAxNDg5OTc0OTA4NTc5.MlxC4uMWdri3ILIJNOppFYFDuJod-4KNvqBChlRJeOAg.PKc7J8GHgVjniEiihrLkz8S9-ICYUUM4VDgxZODGCoAg.JPEG/LG-CNS_오픈소스-데이터_2.jpg?type=w1200)  
파이썬으로 작성된 자유-오픈 소스 소프트웨어[편집]
* 아나콘다(Anaconda)
* 비트토렌트(BitTorrent)
* 메일맨(MailMan)
* 모인모인(MoinMoin Wiki)
* 플러커(Plucker)
* 포티지(Portage)
* 파이솔(PySol)
* 뷰CVS(ViewCVS)
* Zope / Plone
* Trac
* 장고 (웹 프레임워크)
* 드롭박스(Dropbox)  

##4-2. 파이썬 성공사례##  
파이썬 성공 사례
소개
저는 1994 년부터 C 및 C ++로 프로그래밍을 해왔으며 Windows 시스템 프로그래밍에서 많은 팀을 이끌었습니다. 2007 년 Enovad의 Armadillo 스팸 방지 소프트웨어 프로젝트와 관련하여 Windows와 Linux 모두에서 소프트웨어를 실행해야한다는 요구 사항이있었습니다.
이를 위해 필자는 숙련 된 Windows 시스템 개발자 팀을 재교육하여 Linux에서 제품을 제공 할 수 있어야했습니다. 나에게 유용한 도구와 프로그래밍 언어를 재평가하기로 결정했으며, 이로 인해 Python을 크로스 플랫폼 개발 솔루션으로 조사하게되었습니다.
Armadillo 소개
Armadillo 프로젝트는 여러 도메인과 플랫폼에서 작동하는 SMTP 전자 메일 필터링 프록시입니다. 이 프로젝트는 Windows 전자 메일 서버를 생성하고 전자 메일 호스팅에 스팸 방지 및 바이러스 필터링 프록시를 제공하는 파트너 비즈니스의 요구를 충족시키기 위해 만들어졌습니다.
우리는 오픈 소스 전자 메일 서버를 사용하고 개선하는 것을 고려했지만 Windows에서 작동하도록하는 데 어려움을 겪었습니다. 중요한 안티 스팸 개발 (milter.org 참조)이 포함 된 대부분의 메일 서버는 엄격하게 Unix / Linux 기반입니다. Windows로 이식하는 것은 너무 어려워 보였습니다. 예를 들어 SendMail은 Windows에서 제대로 작동하지 않는 프로세스 인스턴스 모델을 사용하는 반면 maildir과 같은 일부 전자 메일 저장 형식은 유닉스 파일 시스템 구현의 특성에 잘 의존합니다.
Armadillo는 이전에 작성한 일부 필터링 구성 요소와 제 3 자로부터 라이센스를 얻을 수있는 일부 구성 요소를 기반으로합니다. 이들 모두는 C로 작성되었으며 C 라이브러리로만 사용할 수 있습니다.
필터링 SMTP 프록시는 스마트 스풀러, 라이브러리 필터링을위한 플러그인 아키텍처, 스팸 / 바이러스 보고서 생성기, 수신자, relayer, 여러 독립 도메인을위한 정책 객체, 모니터 객체 및 Apache 및 IIS에서 PHP로 실행되는 웹 구성 GUI로 구성됩니다.
![2](https://www.python.org/m/about/success/enovad/armadillo-web.gif)


Armadillo 스팸 필터링 프로세스 개요 확대
왜 파이썬인가?
"Mono"가 지원하기 때문에 C #을 고려했습니다. 여기에있는 사람들은 이미 Windows에서 C # 개발에 정통했습니다. 그러나 우리는 Windows에서 개발 된 코드가 Mono에서 똑같이 잘 작동 할 것이라는 확신이 없었으며 모든 개발은 Mono에서 누락 될 수있는 API를 적극적으로 피할 필요가있었습니다. Windows와 Linux에서 IDE의 안정성과 기능 세트의 차이점도 문제였습니다. 결과적으로 파이썬을 포함한 다른 옵션을 살펴 보았습니다.
우리 조사의 시점에서 파이썬은 버전 2.5에 도달했고, 우리가 느낀 것은 믿을 수있는 수준의 성숙이었다. "메인 스트림"선택은 아니지만, 파이썬은 크로스 플랫폼 능력과 언어가 팀에 가져올 수있는 생산성 때문에 매력적이었습니다.
일부 팀 구성원은 회의적이었고 시스템 프로그래밍을 위해 C / C ++의 검증 된 기능을 선호했습니다. 우리는 나머지 구성원이 다른 구성 요소에 Python을 사용하는 동안 해당 구성원이 제품 구성을 위해 웹 GUI에서 작업하기로 결정했습니다.
이행
우리는 스레드를 사용하는 대신 비동기 스타일로 Armadillo를 구현하기로 결정했습니다. 처음에는 비동기 프로그래밍을위한 인기있는 프레임 워크 인 Twisted를 사용할 계획이었습니다. 그러나 일부 스트레스 테스트를 수행 할 때 파이썬 표준 라이브러리 모듈 asyncore는 강력하고 빠르지 만 우리의 목적에 사용하기에 충분히 쉽지 않은 것으로 나타났습니다.
여러 다른 표준 라이브러리도 사용되었고, 우리는 ActiveState가 제공 한 파이썬 레시피를 사용했다. 프로젝트에 통합 된 C 필터링 라이브러리는 확장 모듈로 래핑되었습니다.
개발 환경의 경우 기본 IDE로 Wing IDE를 사용했습니다. 우리의 테스트 머신은 Linux와 Windows 모두에서 실행되었지만 Wing IDE를 사용하여 Windows에서 모든 주요 개발 작업을 수행 할 수있었습니다.

![3](https://www.python.org/m/about/success/enovad/architecture-web.gif)


아르마 딜로 아키텍처 개요
코 테스트와 표준 라이브러리 모듈 unittest는 프로젝트에 강력한 단위 테스팅 토대를 제공했습니다. 이는 높은 코드 품질을 유지하는 데 도움이되는 개발 프로세스의 핵심 구성 요소였습니다.
정말로 축복이었던 Python 개발의 한 가지 작은 기능은 대화식 Python 셸에서 텍스트 처리 코드 또는 코딩 가정을 신속하게 테스트 할 수있는 기능이었습니다.
결과
4 개월 후 팀은 전체 프로젝트에서 C / C ++을 사용했을 때 예상했던 것보다 3 개월 빨라진 필터링 제품을 보았다는 사실에 놀라움을 금치 못했습니다.
여러 도메인에서 독립적 인 정책을 지원하는 안티 스팸 / 바이러스 필터링, 리소스 사용량이 적게 든든한 24x7 운영, 자체 생성 된 스팸보고, DoS (서비스 거부) 기능, 플러그 인 영어 및 중국어 스팸 방지 및 현지화 된 스팸 필터, 인기있는 SMTP 서버에 투명하게 릴레이 할 수있는 AUTH LOGIN / PLAIN 용 SMTP 인증 프록시가 있으며 Windows 및 Linux 모두에서 실행되었습니다.
우리는 이후 여러 회사에 제품을 성공적으로 라이선스했으며 리뷰에서 인기있는 브랜드 경쟁 제품을 제쳤습니다. 이 제품은 Python이 스크립팅 언어가 아닌 상업용 시스템 수준의 개발에 적합하다는 증거로, 적어도 여기 팀에게 있습니다.
Python은 현재 모든 회사의 시스템 개발 프로젝트에서 선호하는 언어입니다. 물론 디바이스 드라이버는 제외됩니다!
아르마 딜로 아키텍처 개요
코 테스트와 표준 라이브러리 모듈 unittest는 프로젝트에 강력한 단위 테스팅 토대를 제공했습니다. 이는 높은 코드 품질을 유지하는 데 도움이되는 개발 프로세스의 핵심 구성 요소였습니다.
정말로 축복이었던 Python 개발의 한 가지 작은 기능은 대화식 Python 셸에서 텍스트 처리 코드 또는 코딩 가정을 신속하게 테스트 할 수있는 기능이었습니다.
결과
4 개월 후 팀은 전체 프로젝트에서 C / C ++을 사용했을 때 예상했던 것보다 3 개월 빨라진 필터링 제품을 보았다는 사실에 놀라움을 금치 못했습니다.
여러 도메인에서 독립적 인 정책을 지원하는 안티 스팸 / 바이러스 필터링, 리소스 사용량이 적게 든든한 24x7 운영, 자체 생성 된 스팸보고, DoS (서비스 거부) 기능, 플러그 인 영어 및 중국어 스팸 방지 및 현지화 된 스팸 필터, 인기있는 SMTP 서버에 투명하게 릴레이 할 수있는 AUTH LOGIN / PLAIN 용 SMTP 인증 프록시가 있으며 Windows 및 Linux 모두에서 실행되었습니다.
우리는 이후 여러 회사에 제품을 성공적으로 라이선스했으며 리뷰에서 인기있는 브랜드 경쟁 제품을 제쳤습니다. 이 제품은 Python이 스크립팅 언어가 아닌 상업용 시스템 수준의 개발에 적합하다는 증거로, 적어도 여기 팀에게 있습니다.
Python은 현재 모든 회사의 시스템 개발 프로젝트에서 선호하는 언어입니다. 물론 디바이스 드라이버는 제외됩니다!






  
## 4. 오픈소스 공유 사이트 ##
1. Visual C++, C# and Visual Basic 및 윈도우즈 .Net에 관련된 소스코드들이 공유되는 대표적인 사이트 
http://www.codeguru.com/ 

2. 인터넷 상의 돌아다니는 코드들을 모아놓은 사이트 
http://www.planet-source-code.com/ 

3. Codeguru와 더불어 많은 소스코드와 튜토리얼을 제공하고 있는 사이트 
http://www.codeproject.com/ 

4. 전세계를 석권하고 있는 구글에서 제공하는 오픈소스 사이트 
http://code.google.com/ 
http://code.google.com/projects.html 

5. C++, Visual Basic, ASP, sourcecode, programming, javascript, code, delphi, ... 일반적인 조그만 코드들이 많이 모여있음. 
http://www.programmersheaven.com/ 

6. OSI에 대한 정보가 나와 있는 사이트 
http://www.opensource.org/ 

7. 프로젝트 단위의 소스코드를 오픈해주는 세계에서 가장 유명한 사이트 
http://sourceforge.net/index.php 

8. 자바스크립트가 많이 오픈되어 있는 사이트 
http://javascript.internet.com/ 

9. Gamelan.com is a leading site for Java articles, tutorials, news, discussions, and other resources. ... 
http://www.developer.com/open/ 

10. 세계적인 오픈소스에 대한 라이센스 정책을 세우는 GNU 사이트 
http://www.gnu.org/copyleft/gpl.html 

11. 세계적인 모바일 업체인 노키아에서 공유하고 있는 소스코드 사이트 
http://opensource.nokia.com/projects/S60browser/ 

12. 애플컴퓨터를 위한 오픈소스 사이트 
http://developer.apple.com/opensource/index.html 

13. 영국의 개발자들의 소스코드 공유 커뮤니티 사이트 
http://www.developerfusion.co.uk/ 

14. 한국의 대표적인 VS 개발자 공유 사이트 
http://www.devpia.com/ 

15. 개발자 포럼 및 소스공유사이트, BREW에 대한 정보 제공을 잘해주고 있는 사이트 
http://www.developer.com/ws/brew/ 

16. 비주얼C 관련 정보 및 여러 프로그래밍 언어에 관한 포괄적인 정보. 여러 프로그래밍 언어의 링크 제공 
http://www.devx.com/ 

17.  C++ 관련 소스. 여러 다른프로그래밍 소스및 정보 
http://www.programmersheaven.com/ 

18. C++ 소스. 여러 프로그램밍 언어의 소스 
http://www.sourcebank.com/ 


출처: http://breathair.tistory.com/120 [승진이의 세상 살아가는 이야기]  