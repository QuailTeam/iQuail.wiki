# Creating your first installer
![installer example window](https://i.imgur.com/NwdST4z.png)

## Understanding iquail
The installer you are going to build will be a python script.

But don't worry you don't need to be an expert in python to use iquail.

Things you will always need to call in order to write your installer:

`import iquail`

`iquail.run(solution, installer, builder(optional), controller (optional))`

### Explaining `iquail.run` arguments
* `solution`:
This argument defines how your project is going be retrieved during installation
For example, your project can be downloaded during the installation, or it can be embedded in the installer.

* `installer`:
This argument defines installation information. (name, icon, publisher, if your app is console or gui, etc)

* `builder`:
This argument defines build information. (installer icon, additional build commands)

* `controller`:
This argument defines the behavior of the installer. With this argument you can define if you want a GUI during the installation or console. You can also change the behavior of iquail (see [this example](https://github.com/QuailTeam/iQuail/blob/master/examples/cmder_gui.py))










