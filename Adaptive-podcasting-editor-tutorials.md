# Written tutorials

## Extending the mindcast introduction tutorial

In this tutorial we are going to modify an existing podcast made with the editor. It is not possible to edit an adaptive podcast not made with the editor (NB: editorFile.json will be missing from the podcast zip file)

Download the mindcast introduction zip file here - [https://connectedstudio-perceptivepod.s3.eu-west-1.amazonaws.com/editorDemos/The-mindcast-introduction-AP-editor.zip](https://connectedstudio-perceptivepod.s3.eu-west-1.amazonaws.com/editorDemos/The-mindcast-introduction-AP-editor.zip)

Then extract the contents to an empty directory but keep the podcast zip file.

Switching to the editor, we are going to upload the mindcast introduction zip from [here](https://connectedstudio-perceptivepod.s3.eu-west-1.amazonaws.com/editorDemos/The-mindcast-introduction-AP-editor.zip). Click the upload file tab in the info box.



The default web editor screen with the upload option

After a few seconds, you will see the podcast laid out on the canvas.


The mindcast introduction loaded in the web editor
Pressing the preview file button will start the podcast and you will see the elements being played turn from their original colour to black.


The mindcast introduction previewed in the web editor
As the preview plays, you can follow the playing elements by scrolling to the right.


The mindcast introduction previewing along the sequence
When you are ready, hit stop and try entering a new value in the first two Pause elements. Then start the podcast again. You will notice the delay in the female & male audio but the parallel audio will keep playing despite the delay.


The mindcast introduction previewing along the sequence with a new pause value
Another quick change you can make is to the audio files themselves.
If you pick the first audio element and press the underlined Change Start time/Duration. The attributes of the audio element will be revealed.
The start time is where the audio will start within the audio file, and duration is how long the audio file will play for. This is a good way to speed up debugging a podcast without having to listen to the whole podcast again and again. Just like the skip element button which is available while previewing.


The mindcast introduction with a different pause value
Now we are going to make more significant changes by duplicating the audio with a different delay. Create another pause and audio element, then make some room for them between the first set of audio pause elements and connected audio elements.


The mindcast introduction with added pause and audio elements
Once in place, the podcast will not play as we have not added an audio file to the new audio element.


The mindcast introduction with user changes
To add an audio file we click the choose file and with the file browser select  03_woman_pop_1_02.ogg to add it to the podcast again.


Choosing a audio file to add to the podcast
Once added, add a pause element.
Then duplicate step 11 for the male 04_man_pop_1_01.ogg


The mindcast introduction with a number of user changes
The effect is an interesting one and demonstrates how easy it is to experiment with the editor.