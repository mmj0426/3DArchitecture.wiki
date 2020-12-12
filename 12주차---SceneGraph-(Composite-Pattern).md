UML : SceneGraph + Composite Pattern
=========================
![Untitled Diagram](https://user-images.githubusercontent.com/52391149/101970944-ecb1a180-3c70-11eb-8c73-c307a872b905.jpg)


- 이전 구조 : 오브젝트의 자식 클래스로 Renderable Object, NonRenderable Object 구조를 가짐
- Composite Pattern을 접목시켜 오브젝트를 상속받아, Renderable Object와 NonRenderable Object는 Composite 클래스로서 표현할 수 있다.
- Scene Graph 구성이 가능하다

Composite Pattern
=======================


![Untitled](https://user-images.githubusercontent.com/52391149/101970988-3dc19580-3c71-11eb-9d28-2e21b874c426.png)


- 단일 객체와 복합 객체(객체들의 집합)를 동일하게 사용하고자 할 떄 사용
- 구조적으로 Scene Graph를 표현하면 Composite Pattern과 비슷해진다.