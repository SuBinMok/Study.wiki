**특징**
1. 68개의 점으로 이루어져있음.
2. 눈, 코, 턱라인, 입술 영역
3. 점과 점 사이의 거리를 구할 수 있음. 기울기도 마찬가지.

랜드마크를 이용해 얼굴의 position을 조정하기 위해서는 다음 작업이 필요하다.

1. 사진 속 모든 얼굴 찾기 (find face in image)
2. facial features 분석하기 (analyze facial features)
3. 얼굴이 틀어진만큼 사진 rotation하기. (rotation image)

![from Adrian Rosebrock's post](https://www.pyimagesearch.com/wp-content/uploads/2017/04/facial_landmarks_68markup-768x619.jpg)
[이미지 출처](https://www.pyimagesearch.com/2017/04/03/facial-landmarks-dlib-opencv-python/)

* 1. 얼굴 영역 찾기.
	- 얼굴 영역은 랜드마크를 이용해서 찾을 수 있다. 
	- [LandMark code](https://github.com/SuBinMok/Study/blob/master/face_landmarks.py)

* 2. facial features 분석하기

	- 나는 얼굴의 틀어진 정도를 눈 앞머리(40번, 43번), 코-수직(28번, 34번)을 각각 따로 만들어 제시하고자 함.
	- 둘의 원리는 같음. 
		- 눈 앞머리 영역을 이용한 경우
			1. 40번과 43번의 x, y 좌표 값을 구한다.
			2. 기준 점을 구한다. (40번의 점을 기준으로 구한다.)
			3. 수평일 경우 40번과 43번의 x, y 좌표 값을 추측한다

			  추측한 좌표 43번" : 43번은 40번의 x, 43번의 y
			4. 40번-43번의 길이와 40번-43번"의 길이를 구한다.

			  두 점 사이의 거리 공식 : √((x1 - x2)² + (y1 - y2)²)
			5. 두 변의 길이를 알 때 각도를 구할 수 있다. 이를 이용해 각도를 구한다.

			  sinθ = 40번-43번"의 길이 / 40번-43번의 길이(이때 θ는 구하고자 하는 각도)

* 3. 얼굴이 틀어진만큼 사진 rotation하기.
	* 디그리(degree)
		* 우리가 흔히 쓰는 각도. 
		* 90도, 70도 등.
		* 라디안 -> 디그리: x degree = x * π / 180 radian

	* 라디안(radian)
		* 호의 길이가 반지름과 같게되는 만큼의 각을 1 라디안이라고 함.
		* 1 radian ≒ 57.3도
		* 디그리 -> 라디안: x radian = x * 180 / π degree
	

※참고※

[Adrian Rosebrock's post](https://www.pyimagesearch.com/2017/04/03/facial-landmarks-dlib-opencv-python/)

[Satya Mallick's post : Learn OpenCV](https://www.learnopencv.com/facial-landmark-detection/)

[How to install dlib : writing by Adrian Rosebrock ](https://www.pyimagesearch.com/2017/03/27/how-to-install-dlib/)