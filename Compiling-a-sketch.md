Before following this tuturial, be sure to have SMCE and all the dependencies setup ([See here](../wiki#setup-with-prebuilts)).
## Compiling and running a sketch

Once the application has started, you'll be greeted by very minimal GUI.  
To begin we have to create a sketch instance window, be clicking the + button in the top left corner; a window should slide out asking you to open a sketch.

So let's quickly create a sketch that we can work with, create a folder on your computer named `basic_sketch` and in that folder create a new file with the name `basic_sketch.ino`. Open it and put in the following content:
```cpp
void setup() {
    Serial.begin(9600);
    Serial.println("Hello world!");
}

void loop() {
    Serial.println("This will get printed every second!");
    delay(1000);
}
```
_**note:** It is important that folder and the file share the same name._

Now let's get back to the emulator, as you now have a sketch to compile, click the `open` button and navigate to the location of your previously created sketch. Select it and press open or double click it, the window should now change to the control panel.

![](https://i.imgur.com/wBkzhcw.png)

_**note:** If it does not and says something akin to "Unsuitable environment" go back to the setup instructions, you are likely missing CMake._

The only thing left to do is hit the blue `Compile` button and wait, you will be notified when the compile succeeded, if you want to watch things move open the `log` window in the bottom left. It's the same place where you will find compilation errors if things failed.

Once compiled you will see a car has appeared and the attachment list has populated, hit start and open the `Serial` window on the bottom left; you should see text being printed out.

![](https://i.imgur.com/V7DLNdT.png)

_**note:** the first time will take considerably longer as it needs to download some Arduino dependencies._

That's pretty much it, there's not much to it; while you are at it you can test out the `Suspend`, `Follow` and `Reset pos` buttons to see what they do. To stop the sketch press `Stop`, the window won't disappear so you can recompile same sketch directly.