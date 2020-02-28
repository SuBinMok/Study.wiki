# Haar like feature(유사 하르 특징)

※ 공부중으로 정확하지 않을 수 있습니다. 

정확한 정보는 "Viola Paul, and Michael Jones. "Rapid object detection using a boosted cascade of simple features." Proceedings of the 2001 IEEE computer society conference on computer vision and pattern recognition. CVPR 2001. Vol. 1. IEEE, 2001."을 참고하시기 바랍니다.

***
2001년 "Rapid object detection using a boosted cascade of simple features"에서 Paul Viola와 Michael Jones가 제안함.

이 알고리즘은 크게 세 단계로 이루어져 있다.

1. Integral Image(new image representation)
2. Learning Algorithm Based on AdaBoost.
3. Cascading Classifiers

현재 google scholar에서 20298회 인용된 것으로 나옴.
***

+ **Integral Image(적분 영상)**
	- 새롭게 제안하는 방식이며 매우 빠르게 특징을 판단한다.
	- intermediate representation for the image를 Integral Image로 부름.
	- 특정 영역의 픽셀 값의 총합을 쉽게 구할 수 있다.
	- Integral Image 구하기
		- ![https://en.wikipedia.org/wiki/Summed-area_table](https://wikimedia.org/api/rest_v1/media/math/render/svg/c0446cbb98b354c775cace4853a3aa0ba093ded6)
[이미지 출처](https://en.wikipedia.org/wiki/Summed-area_table)
		- ![https://en.wikipedia.org/wiki/Summed-area_table](https://upload.wikimedia.org/wikipedia/commons/5/58/Summed_area_table.png)
[이미지 출처](https://en.wikipedia.org/wiki/Summed-area_table)
		- ![https://en.wikipedia.org/wiki/Summed-area_table](https://wikimedia.org/api/rest_v1/media/math/render/svg/020c449d02ef8ad7a083ae5212f2890e20d43295)
[이미지 출처](https://en.wikipedia.org/wiki/Summed-area_table)
			+ 위 그림을 수식으로 표현함.
			+ 붉은색 박스 영역 = (점 D까지 넓이 - 점 B까지 넓이 - 점 C까지 넓이) + 점 A까지 넓이
			+ 점 A까지 넓이를 더하는 이유는 점 B, 점 C까지 넓이를 빼면서 점 A까지 넓이가 두 번 빠졌기 때문이다. 

+ **Learning Algorithm Based on AdaBoost**
	- AdaBoost를 사용하여 중요 특징들을 선택하여 분류기를 구성.
	- Supervised(지도학습) 사용
	- Boost란?
		+ AdaBoost의 original form인 Boost는 simple한(또는 약하다고 불림) 학습 알고리즘의 분류 성능을 높이기 위해 사용됨.
		+ 즉, 간단히 말하자면 약한 분류기가 여러 개가 되어 강한 분류기로 작동(parallel한 과정이 아닌 sequential한 과정)
	- AdaBoost란?
		+ Adaptive(적응적) + Boost
		+ 간단한(약한) 분류기들이 상호보완 하도록 단계적(순차적)으로 학습
		+ 간단한(약한) 분류기들을 순차적으로 학습시킬 때, 먼저 학습된 분류기가 잘못 분류한 결과 정보를 다음 학습기에서 사용하여 이전 분류기의 단점을 보완하도록 함. 
		
		  즉, 오분류된 샘플의 가중치를 adaptive하게 바꾸며 잘못 분류되는 데이터에 더 집중해 학습을 하게 함.

+ **Cascade**
	- first classifier의 positive한 결과(통과)는 second classifier에 높은 detection rate를 준다. 
	- 만약 second classifier의 negative한 결과(불통)는 sub_window(분류기)를 바로 거부, 계속 반복한다.
	- AdaBoost를 통해 훈련되었으며 false negative를 minimize 한다. (*false negative는 긍정 답이 부정으로 잘못 분류되는 것)


얼굴에서 특징이 되는 부분: 눈, 미간, 코, 입술, 얼굴형 등


Haar의 단점 : 얼굴 정면은 인식을 잘하나 얼굴이 좀 기울어지면 인식률이 떨어지고, 측면 얼굴을 잘 찾지 못함. 
또한 눈을 찾고자 할 때 입이 잡히는 등 오류가 많음. 이러한 오류는 조건을 걸어 완화 시킬 수 있을 것 같음.
그러나 gray 영상을 가지고 연산을 하기 때문에 기본적으로 빛의 세기에 약하다.


[Haar Cascades github](https://github.com/opencv/opencv/tree/master/data/haarcascades)

[※아래를 참고하여 작성하였습니다.]
1. Viola Paul, and Michael Jones. "Rapid object detection using a boosted cascade of simple features." Proceedings of the 2001 IEEE computer society conference on computer vision and pattern recognition. CVPR 2001. Vol. 1. IEEE, 2001.
2. https://m.blog.naver.com/PostView.nhn?blogId=tlaja&logNo=220846007775&proxyReferer=https%3A%2F%2Fwww.google.com%2F
3. https://webnautes.tistory.com/1352
4. https://eehoeskrap.tistory.com/95