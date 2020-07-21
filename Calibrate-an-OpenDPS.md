# Welcome to my OpenDPS-Wiki!

When I was doing my first steps with OpenDPS I've owned a DPS3003 device, but I was missing the calibration coefficients for this model. Next similar model seemed to be a DPS3005. I've implemented this set and started first tests with the device. But, of course, I was not satisfied and I started working with the calibration routines implemented in dpsctl.py. In my application I needed to repeat this calibration several times but I run into issues do to noisy signals. Finally I decided to built-up my own software for calibration purposes.

### As I love to code in VB.NET I started a project called OpenDPS-VB!

OpenDPS-VB uses the same method to calibrate a device like dpsctl.py but I did some changes. Most important difference is a step by step routine where I am able to repeat each single step.

So, how does it work?

![]("D:\Daten\Pictures\OpenDPS-VB\Running.PNG")



