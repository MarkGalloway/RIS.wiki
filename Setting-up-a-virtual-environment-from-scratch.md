Dependencies, if necessary:</br>
`$ easy_install pip`</br>
`$ pip virtualenv`</br>

Create virtual environment:</br>
`$ mkdir ~/virtenv`</br>
`$ mkdir ~/virtenv/RIS`</br>
`$ virtualenv -p /usr/local/bin/python3.4 virt_env/RIS`</br>

Enter virtual environment and install libraries:</br>
`source virt_env/RIS/bin/activate`</br>
`(RIS) pip install yolk`</br>
`(RIS) pip install Flask`</br>

Create the requirements.txt:
`(RIS) $ pip freeze > requirements.txt`

