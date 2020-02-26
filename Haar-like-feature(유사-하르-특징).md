# Haar like feature(유사 하르 특징)

※ 공부중으로 정확하지 않을 수 있습니다. 

정확한 정보는 "Viola, Paul, and Michael Jones. "Rapid object detection using a boosted cascade of simple features." Proceedings of the 2001 IEEE computer society conference on computer vision and pattern recognition. CVPR 2001. Vol. 1. IEEE, 2001."을 참고하시기 바랍니다.

***
2001년 "Rapid object detection using a boosted cascade of simple features"에서 Paul Viola와 Michael Jones가 제안함.

이 알고리즘은 크게 세 단계로 이루어져 있다.

1. Integral Image(new image representation)
2. Learning Algorithm Based on AdaBoost.
3. Cascading Classifiers

현재 google scholar에서 20298회 인용된 것으로 나옴.
***

+ Integral Image
	- 새롭게 제안하는 방안이며 매우 빠르게 특징을 판단한다.
+ Learning Algorithm Based on AdaBoost.
	- AdaBoost를 사용하여 중요 특징들을 선택하여 분류기를 구성.
	- Supervised(지도학습) 사용


약한 분류기가 여러 개가 되어 강한 분류기로 작동

얼굴의 특징 :  눈, 눈썹, 코, 입, 귀, 얼굴 윤곽선 등

이러한 정보는 사진에서 얼굴 영역을 찾거나 더 나아가 얼굴 인식 등을 할 수 있다.
