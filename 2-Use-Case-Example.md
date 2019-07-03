### Recommended procedure
* Open the GUI (start DCLD.exe)
* Go to the _Source Code_ tab on the **right**
* Specify the target paths for every of the four file to be generated (assembly, C-source, C-header, Library header)
* Choose a name Prefix for the controller on the _Source Code_ tab on the **left**
* Go to the _Controller_ tab on the **left** and select the _Bode Plot_ tab on the **right**
* Select your controller, scaling method and adjust poles and zeros
* Check the rounding error of the coefficients (A-coefficients are the most critical ones)  
    => The coefficient table should not show warnings (yellow or red) on any of the coefficients!
* Select the _Source Code_ tab on the **left** and the _Timing_ tab on the **right**
* Choose your code options (context saving, anti-windup, etc.)
* Click _Tools_ => _Generate Code_ (ALT+G)
* Click _Tools_ => _Export Generated Files_ => _Export Files_ (SHIFT+F5)
* Save the configuration by clicking _File_ => _Save/Save As…_ (CTRL+S)
