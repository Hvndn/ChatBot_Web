<<<<<<< HEAD
# CHATBOT_WEB

AI ChatBot that uses Python Tensorflow and Natural Language Processing (NLP) using TFLearn as a learning engine. This is capable of interacting multiple ways. Each of these module are functioning independently.
An AI ChatBot using Python, TensorFlow, and Natural Language Processing (NLP) with TFLearn as the learning engine. The project is modular and supports multiple interaction methods.

* Web interface
* Reset Api
* GUI
* CLI

And also you can train your own data model which suit to your business model. The data model format is not complex. 

### Installing

Program requires following dependencies
This program requires the following dependencies:

* Python >= 3
* Tensorflow [Click here](https://www.tensorflow.org/install/)

After successfully installation of above dependencies, you need to follow these steps in order to train the bot. 
After successfully installing the above dependencies, follow these steps to train the bot.

* You can find [data model](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/Bot/content.json) from */Bot/content.json* and change the content as you wish. 
* Execute [train.py](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/Bot/train.py) file which is inside */Bot/* directory to train the model that you have prepared.
* Then, You are done!
1. You can find the data model in `Bot/content.json`. Modify the content as you wish.
2. Execute the `Bot/train.py` script to train the model with your prepared data.
3. You are done!

#### Compatibility Fixes for Newer Library Versions

If you encounter errors during training or execution, you may need to apply the following fixes for compatibility with newer versions of libraries like `Pillow` and `TFLearn`.

1.  **For `data_utils.py` (in TFLearn):**
    The `Image.ANTIALIAS` constant has been deprecated. Replace it with `Image.Resampling.LANCZOS`.
    ```python
    # In data_utils.py
    resize_mode=Image.Resampling.LANCZOS
    ```
2.  **For `recurrent.py` (in TFLearn):**
    The `is_sequence` check might fail. Redefine the function for better compatibility.
    ```python
    # In recurrent.py
    from collections.abc import Sequence
    def is_sequence(seq):
      """Redefine is_sequence for compatibility."""
      return isinstance(seq, Sequence) and not isinstance(seq, str)
    ```


## Getting Started

You can interact with chat bot any of these four method

#### Web interface
Django framework is used to implement this web app. You can install Django by fallowing these steps from [here](https://www.djangoproject.com/download/)

*After installation of Django framework, you need to follow these steps*

* Find [settings.py](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/CHATBOT_WEB/settings.py) file inside */CHATBOT_WEB/* directory.
* Replace 96 line according to the path of the static folder of your project under *STATICFILES_DIRS * variable. 
* Then execute following command inside the root directory.

```
python manage.py runserver
```

![web](https://user-images.githubusercontent.com/7195953/34638687-2e3b728c-f2f7-11e7-9843-0e0992c2c1d3.PNG)

#### Rest api
This app allows you to interact with bot using a rest api. You can find the [controller](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/CHATBOT_WEB/Api/controller.py) file from */CHATBOT_WEB/Api/controller.py* location. To execute this Rest api you also need to install [Django framework](https://www.djangoproject.com/download/) 


* Request URL     &nbsp;&nbsp;&nbsp;: http://127.0.0.1:8088/api
* Request Type    &nbsp;&nbsp;&nbsp;: 'POST'
* Pay load        &nbsp;&nbsp;&nbsp;: ```{"msg" : "What is your name"}```
* Response        &nbsp;&nbsp;&nbsp;: ```{"ques" : "What is your name", "res":"I'm Slack", "time" :"2018-01 10:07:32"}```


![api](https://user-images.githubusercontent.com/7195953/34638814-b46d1cbe-f2f9-11e7-916b-b79ef0eeff0c.PNG)

#### GUI

You can find UI directory from root directory and then execute [ChatView.py](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/UI/ChatView.py) file. Before executing this you need to install pygubu. Pygubu is a RAD tool which helps to develop python tknter base user interfaces.
* Download pygubu from [here](https://pypi.python.org/pypi/pygubu).
* And then extract .tar.gz file and execute following command.

```
python setup.py install
```
* Then execute [ChatView.py](https://github.com/Sweatnessstrong/CHATBOT_WEB/blob/master/UI/ChatView.py) file inside */UI* directory.

![ui](https://user-images.githubusercontent.com/7195953/34639820-4645c196-f30d-11e7-881a-ffb51ace6341.PNG)


#### CLI

<!-- CLI tool removed from this repository. Use Web interface, REST API or GUI (if available) to interact with the bot. -->


## Built With

* [Tensorflow](https://www.tensorflow.org/get_started/) - Build neural network
* [Django](https://www.djangoproject.com/) - Web application
* [Tkinter](https://wiki.python.org/moin/TkInter) - GUI
* [Pygubu](https://pypi.python.org/pypi/pygubu) - To Design GUI



1. data_utils.py -> thay dòng 
def resize_image(in_image, new_width, new_height, out_image=None,
                 #resize_mode=Image.ANTIALIAS):
		resize_mode=Image.Resampling.LANCZOS):
    """ Resize an image.

2. recurrent.py -> thay dòng
def is_sequence(seq):
  """Tự định nghĩa lại hàm is_sequence để tương thích."""
  return isinstance(seq, Sequence) and not isinstance(seq, str)
=======
# ChatBot_Web
Chatbot
>>>>>>> 92c9d1edf66bcec06b134b10e2ae43be1f82f6a5
