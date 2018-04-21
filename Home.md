##Polyglot 

sudo apt-get install python-numpy libicu-dev 
sudo pip3 install polyglot PyICU pycld2 morfessor

from polyglot.downloader import downloader
downloader.download()
>d TASK:sentiment2
>d TASK:embeddings2
>d TASK:ner2
from polyglot.text import Text
>>> Text("test").sentences[0].entities[0].positive_sentiment
