Dependencies, if necessary:  
`$ easy_install pip`  
`$ pip virtualenv`  

Create virtual environment:  
`$ mkdir ~/virtenv`  
`$ mkdir ~/virtenv/RIS`  
`$ virtualenv -p /usr/local/bin/python3.4 virt_env/RIS`  

Enter virtual environment and install libraries:   
`source virt_env/RIS/bin/activate`   
`(RIS) pip install yolk`   
`(RIS) pip install Flask`   

Create the requirements.txt:   
`(RIS) $ pip freeze > requirements.txt`   


