at first we have to check, Is the python istalled to our OS or not; to check that we have to open terminal and type:

    python --version 

For create enviroment in we have to type:

    python -m venv

After that, we have to make a directory and enter the directoy by type:
    
    mkdir [directory name] & cd [directory name] 

run this command for create the enviroment in the folder:

    python -m venv venv

for activate the enviroment we have to run this command:

    venv\Scripts\activate

if face any permission issue to run the enviroment then run:

    Set-ExecutionPolicy RemoteSigned -Scope Process

now we have to run this command for open notepad:

    notepad app.py

in the notepad we have to type :
    
    from flask import Flask
    app = Flask(__name__)


    @app.route("/")
    def home():
    return "Hello from Flask!"
    if __name__ == "__main__":
    app.run(port=5000)

now, for install flash we have to run:

    pip install flash

for run the app.py file we have to run

    python app.py


........................................................NOW its time to run the file from localhost to public host...............................

for that reason, at first we have to istall the ngrok to our os. After istall it properly we have to make sure that the exe file must be in the main programming folder or not. than we run this command for authorized the ngrok in our OS:

    ngrok config add-authtoken <TOKEN>

and for connect with our localhost:5000 we have to run: 
   
    .\ngrok http 5000

after doing all this process we get a link that can open from anywhere that means we successfly make our local host become public host.....

