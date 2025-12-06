An open source modular smart mirror platform. With a growing list of installable modules, the MagicMirror² allows you to convert your hallway or bathroom mirror into your personal assistant. https://magicmirror.builders/

Check the [documentation website](https://docs.magicmirror.builders/) to find out how to get started.

## Default modules

The following modules are installed by default.
- [**Alert**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/alert)
- [**Calendar**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/calendar)
- [**Clock**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/clock)
- [**Compliments**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/compliments)
- [**Hello World**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/helloworld)
- [**News Feed**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/newsfeed)
- [**Weather**](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/weather)

## Optional Modules

[List of 3rd Party Modules](3rd-party-modules)

## Installing a module

To install 3rd party or your own custom modules just follow these steps:
- Navigate to the modules folder via the following command: `cd ~/MagicMirror/modules`.
- Clone the module from GitHub: `git clone https://github.com/author/module-name` (remembering to replace the URL with that of the module on GitHub).
- Follow any additional instructions in the module readme.
- Add your brand new module to your config! This is the file `config/config.js` that you duplicated earlier. Edit this in your favourite editor and add:
    
```js
    {
        module: 'module name',
        position: 'position',
        header: 'optional header',
        config: {
            extra option: 'value'
        }
    },
```

to the list of modules. You can look at the default modules for examples and further details can be found on the main readme.

[MMM-SenseHat](https://github.com/GEmanuel2558/MMM-SenseHat) – Displays Raspberry Pi Sense HAT sensor data (temperature, humidity, pressure, orientation) and controls the 8×8 LED matrix for status colors or scrolling text.
