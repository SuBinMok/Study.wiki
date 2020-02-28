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
	- [Code](https://github.com/SuBinMok/Study/blob/master/face_landmarks.py)


※참고※

[Adrian Rosebrock's post](https://www.pyimagesearch.com/2017/04/03/facial-landmarks-dlib-opencv-python/)

[Satya Mallick's post : Learn OpenCV](https://www.learnopencv.com/facial-landmark-detection/)

[How to install dlib : writing by Adrian Rosebrock ](https://www.pyimagesearch.com/2017/03/27/how-to-install-dlib/)