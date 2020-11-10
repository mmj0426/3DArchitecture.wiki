오브젝트 구조에 template 적용
===============================
- Init() : 오브젝트 초기화를 위한 template
- Render() : 오브젝트 렌더링을 위함
- Update() : 오브젝트의 업데이트를 위함
- ShutDown() : 오브젝트의 소멸처리를 위함

**생성한 객체가 작동하기 위해 main에 객체생성코드(new)를 제외한 다른 코드는 추가하지 않음**

- 불필요한 코드 추가 방지
- 엔진 내부 구조 은닉



main.cpp
========
`	
        
    //ground
	Ground* ground = new Ground();

	//Apple
	Apple* apple_1 = new Apple();

	//NonRenderableObject
	SampleNonRender* non_render_obj = new SampleNonRender();

	//Character
	Character* hamm = new Character();


	//Camera
	renderer->SetViewMatrix(glm::lookAt(
		glm::vec3(10, 10,15), // Camera is at (4,3,3), in World Space
		glm::vec3(10, 0, 0), // and looks at the origin
		glm::vec3(0, 1, 0)  // Head is up (set to 0,-1,0 to look upside-down)
	));


	do
	{
		//가변 프레임
		if (renderer->isRenderTiming())
		{
			renderer->Draw();
		}

		//고정 프레임
		if (updater->isUpdateTiming())
		{
			updater->Update();
		}

	} while (InputManager::GetInstance()->GetKey(GLFW_KEY_ESCAPE) != GLFW_PRESS && glfwWindowShouldClose(renderer->GetWindow()) == 0);

`
