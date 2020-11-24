[정규식 TEST 하기](http://regexr.com/5gt0u)

## 네이버TV
### 정규식 : tv\.naver\.com[^\s]*?(v\/|embed\/)([-\w]+)([0-9]+)

* https://tv.naver.com/v/16702785 ( 공유 페이지 )
* https://tv.naver.com/v/16702787/list/653391 ( 오른쪽에 리스트 포함된 시청 페이지 )
* <iframe src='https://tv.naver.com/embed/16678772?autoPlay=true' frameborder='no' scrolling='no' marginwidth='0' marginheight='0' WIDTH='544' HEIGHT='306' allow='autoplay' allowfullscreen></iframe>

***

## 카카오 TV
### 정규식 : tv\.kakao\.com[^\s]*?(v\/|channel\/[0-9]+\/cliplink\/|embed\/player\/cliplink\/)([-\w]+)([0-9]+)
* https://tv.kakao.com/channel/3649467/cliplink/414267646
* https://tv.kakao.com/channel/3649467/cliplink/413860740
* https://tv.kakao.com/v/413860740 ( 공유 페이지 )
* <iframe title="사일런트 사이렌(Silent Siren) -  フジヤマディスコ（FUJIYAMA DISCO） PV(자막)" width="640" height="360"src="https://tv.kakao.com/embed/player/cliplink/303917004?service=kakao_tv" allowfullscreen frameborder="0" scrolling="no"></iframe>
* \<embed width="640" height="360" src="https://tv.kakao.com/embed/player/cliplink/303917004?service=kakao_tv">

***

## 유튜브 
### 정규식 : youtube\.com[^\s]*?(v=|v\/|embed\/)([-\w]+)|youtu\.be\/([-\w]+)

* https://www.youtube.com/watch?v=LVpmk8v7s2c&feature=feedrec_grec_index
* https://www.youtube.com/user/IngridMichaelsonVEVO#p/a/u/1/LVpmk8v7s2c
* https://www.youtube.com/v/LVpmk8v7s2c?fs=1&amp;hl=en_US&amp;rel=0
* https://www.youtube.com/watch?v=LVpmk8v7s2c#t=0m10s
* https://www.youtube.com/embed/LVpmk8v7s2c?rel=0
* https://www.youtube.com/embed/LVpmk8v7s2c
* https://www.youtube.com/watch?v=LVpmk8v7s2c
* https://youtu.be/LVpmk8v7s2c

* https://www.youtube.com/watch?v=LVpmk8v7s2c&list=PLwDD5DvCGHNnNM69UOsQp8YCs5405uF1d&index=1&
* https://youtu.be/LVpmk8v7s2c ( 유튜브 공유 URL  ) 
* https://www.youtube.com/watch?v=LVpmk8v7s2c ( # 유튜브  서비스 페이지 )
* <iframe width="560" height="315" src="https://www.youtube.com/embed/LVpmk8v7s2c" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

