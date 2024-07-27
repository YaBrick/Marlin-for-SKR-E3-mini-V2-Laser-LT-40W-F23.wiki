There is a good video showing passes of creating the gcode with ArtCAM (better the 2018 version):
https://youtu.be/R3WOpUCNXA4?feature=shared

The problem is - ...it is in Spanish, and there is a lot of video to translate, but if you have difficulties with the language - you can just repeat what he does in the video
But, you need to import your own laser settings in "profiling tool", they are added by file (located at "ArtCAM" folder of the repo):

![image](https://github.com/user-attachments/assets/a22664f1-a87b-4fd3-8a94-081869d55c26)

AND, THE POSTPROCESSOR SETTINGS!
By default there's no correct gcode postprocessor in the "save toolpath". I suggest you to use my own, a bit modified version of "G-Code (mm) (*.tap)" (located at "ArtCAM" folder of the repo):

![image](https://github.com/user-attachments/assets/77746b07-ac7d-4ded-9e60-c960327228bf)


