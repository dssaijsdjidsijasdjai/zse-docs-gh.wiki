# Narzędzie PyDoc
Link: [https://docs.python.org/3/library/pydoc.html](https://docs.python.org/3/library/pydoc.html)
### Instalacja
To narzędzie jest dostępne jako moduł ~~do instalacji z managera pakietów `pip`~~ przez twórców Python'a    
~~`pip install pydoc`~~  
~~`python3 -m pip install pydoc`~~
### Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie operacyjnym:  
`pydoc -w MojaKlasa`  
`pydoc -w MojModul/MojaKlasa`
Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:  
`python3 -m pydoc -w MojaKlasa`  
`python3 -m pydoc -w MojModul/MojaKlasa`  
### Wynik
![image](https://media.discordapp.net/attachments/735200323416883216/1356359195447918622/image.png?ex=67ec4770&is=67eaf5f0&hm=5c3f562055ca10fd92e478d9fca65483ba57fd936a88e8426af24a5b8b84a020&=&format=webp&quality=lossless)