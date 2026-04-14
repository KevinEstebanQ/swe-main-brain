[[Aprendizaje de tecnologias]]
1. basic Fast API setup:
	1. ![[Pasted image 20260119113850.png]]
		1. Create the ASGI app (Asynchronous Server Gateway Interface) use the decorator to create a new endpoint and create some logic inside
		2. ```Python3
		   @app.get("/address") <--use a function decorator, the func below will
		   be called with any parameters passed to the address or as a payload
		   ```
	2. ```bash
	   uvicorn app.main:app --reload
	   ```
	   used to start the app, {app.main - >  module (app/main.py), : app - > object created inside main, FastAPI instance} --reload is telling uvicorn to restart when the code is changed
	3. the API should now run on http://127.0.0.1:8000/health for our health  endpoint

	4. pydantic lets the user creates baseModels to