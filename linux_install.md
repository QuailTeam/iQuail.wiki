# Linux installation

##### Debian based distros:

``` bash
sudo apt-get install python3 python3-tk python3-pip
python3 -m pip install iquail
```
 
##### Fedora

``` bash
sudo dnf install python3 python3-tk python3-pip
python3 -m pip install iquail
```

##### Arch

``` bash
sudo pacman -S python3 python3-tk python3-pip
python3 -m pip install iquail
```

To check if the installation was successfull :

```bash
python3
>>> import iquail
>>>
```

If your output is different, it seems that the installation may failed.