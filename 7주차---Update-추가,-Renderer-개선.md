UML
=============

![7주차](https://user-images.githubusercontent.com/52391149/96373334-d0c8dc80-11a6-11eb-999f-83bd316c6f0f.jpg)


변경사항 및 설명
====================
1. Update 추가
2. Renderer 개선

- NonRenderableObject로직을 처리하기 위해 프레임별 코드 처리를 하는 코드를 통해 Update를 생성

- 6주차까지의 오브젝트 렌더링은 생성한 모든 객체들에 대해 전부 renderer()를 호출했음. 이는 버그 발생 가능성이 있으며, 작성하지 않으면 오브젝트는 렌더링되지 않음.
- 이를 해결하기 위해 AddObject 함수를 통해 렌더링할 객체를 컨테이너로 관리하고 순회하여 렌더링한다
  : 렌더링을 담당하는 객체가 책임지고 "렌더링"
- 이 또한 NonRnederableObject가 렌더링하는 오브젝트 배열에 추가되지 못하도록 ObjectArray는 IRenderer를 받는다.
