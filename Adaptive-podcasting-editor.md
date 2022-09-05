## User Interface/GUI 

![image52](https://user-images.githubusercontent.com/1649922/188456294-6220b6b9-b23b-4eaa-b437-ecf054c969c7.png)
_Adaptive podcasting editor, default screen_

The interface for the podcast web editor is a drag & drop node interface. There are 2 main elements, the floating information box, which can be moved around, and the buttons on the left which stay fixed on the top left always. The flow of the player is from left to right, with the leftmost element played first before anything else.

The web editor is meant as a way to get started with Adaptive podcasting rather than a complete replacement for writing XML code. Because of this, not every single feature is included in the web editor. 

The web editor exists only in your browser, meaning there is no automatic save option.It's recommended to save regularly using the Create File option. You can open the created file again using the Upload File option. This decentralised way means everything you create stays on your system and is not shared with anyone unless you choose to later. Which has advantages but also the disadvantage if your browser crashes and no session saves.

The canvas of the podcast web editor extends right and down (if needed). There is a button at the top right to extend right. Large complex podcasts will fill the canvas quickly, and it is recommended to consider editing the XML code directly instead for these projects.

The canvas can become messy when removing a lot of elements and may leave old lines around. Don’t worry, they are no longer active and can be ignored. If you would rather have a clean canvas, save your podcast and then refresh the browser tab. This will restart the editor and allow you to load the saved file, starting where you left off.

## Buttons on the left

![image15](https://user-images.githubusercontent.com/1649922/188457243-385e3bb2-cba3-4765-913e-79b0f357545d.jpg)

_Adaptive podcasting editor buttons and info box_

### Preview File
Previews the current podcast in the editor, if valid and complete

![image25](https://user-images.githubusercontent.com/1649922/188458054-626141cb-301d-47cd-996b-7ddd8d658344.png)

_Looking at the preview options in the editor_

### Skip Element
When the editor is playing the created podcast, an option to skip the playing element(s) will become available under the stop preview.

### Create File
Creates a podcast/zip file to the download folder of the host machine. Acts like a save option.

## The Podcast Elements

### Audio

![image29](https://user-images.githubusercontent.com/1649922/188458602-4032d1e4-5424-45dd-82cd-9cc02931c2a7.png)

_The standard audio element with its advanced attributes_

Creates an audio element on the graph, allowing the user to select an audio file (mp3, ogg, wav, aiff, opus, m4a). There are two optional attributes.

Start at: Specifies a time delay before this element will begin to play. This delay is denoted in hh:mm:ss.

Duration: Specifies how long the audio file added should play for. This is denoted in the format hh:mm:ss.

## Text To Speech

![image18](https://user-images.githubusercontent.com/1649922/188458984-5a2dd404-48e7-4f99-9a2c-2d3af87f2f10.png)

_The text to speech element without and with text_

Creates an Text To Speech element on the graph, allowing the user to write freeform text into the podcast, which will be spoken by the player/mobile.

It is recommended to think of each element as everything you would add before a full stop. Longer passages of text are difficult to manage in the editor due to space. The space limit is deliberate due to the jarring nature of playing text to speech in the previewer and on the device.

## Sensor Value

![image53](https://user-images.githubusercontent.com/1649922/188459322-dc7886c6-d596-4dd1-bd90-1d0c25945e97.png)

_The sensor value element with its different options_


Sensor value will read out the data of the sensor/data source using the text to speech engine. All of these are set in the previewer values in the web editor, but change to the device in the Android app/player.


* light sensor (light/dark)

The status of the light sensor

* Date (dd/mm/yyyy)

The current date

* Time (hh:mm)

The current time

* Proximity (near/far)

Is the proximity sensor near or far from an item


* User Contacts (1-1000000)

How many contacts you have stored on the device


* Battery (0-100%)

The current battery level of the device


* City (city/town)

The city or nearest town

 
* Country (country)

The country the device is in


* Battery charging (No charge, USB, mains or wireless charge)

Battery charging method being used to change the device


* Headphones plugged in (plugged in or not)

Are the headphones plugged into the device or not.


* Device mode (normal, silent, vibrate)

Reads out the current phone profile


* Media Volume (0-100%)

The volume level set on the device currently


* User Language Name (Language ISO name)

The language set on the device


* User Language Code (ISO 639-1)

The language code set on the device

## Switch

![image42](https://user-images.githubusercontent.com/1649922/188459910-584b6d10-6212-40b6-b87b-ce7a5319e819.png)

_The switch element with the test option exposed_


Creates a Switch start and end element on the graph (The starting element will include the red (x) and the end one will sit underneath the starting one). It is important to keep them paired as podcasts get more complex.

Switches, as the name suggests, allow a choice between multiple elements. You can put Switches inside of other Switches for more complex podcasts. There is no limit to the elements or level of structures within a Switch.

Each Switch includes a default test and the ability to add another test. The tests can be defined in the information box.

Switches have an Orange line to help when building the podcast.


## Test

![image13](https://user-images.githubusercontent.com/1649922/188460216-e689ed68-d66b-49c6-89cf-017704b92035.png)

_The tests attributes housed in the tests tab inside the info box_

Tests are controlled in the information box.

Each test is defined and used in conjunction with the switch element; you can define as many as you wish and not all of them have to be used. This can be useful as a library of tests for different podcasts.

Further information about the tests are below in the information box section.


## Parallel

![image30](https://user-images.githubusercontent.com/1649922/188460467-c29d0e33-68e1-4448-a0cc-11a23868eb54.png)

_A couple of examples of using the parallel element_


The Parallel element provides the ability to layer other elements such as audio on top of each other.


Creates a Parallel start and end element on the graph (The starting element will include the red (x) and the end one will sit underneath the starting one). It is important to keep them paired as podcasts get more complex.

Parallels, as the name suggests, allow multiple elements to be played at the same time. You can put Parallels inside of Parallels for more complex podcasts. There is no limit to the elements or level of structures within a Parallel.

Parallels have a purple line to help when building the podcast.


## Pause
![image21](https://user-images.githubusercontent.com/1649922/188460765-bb7b8d4c-9ea4-4297-8cba-36bcd0d02cbb.png)

_Pause elements with zero and 0.5 seconds specified_

Creates a Pause element on the graph, allowing the user to specify a delay till the next element is played. Similar to the Audio element Start At, but can be applied to every other element. Time is specified in seconds. 


## Vibrate
![image16](https://user-images.githubusercontent.com/1649922/188460889-19000045-49d3-4775-aeb8-222e3ce6293e.png)

_Vibrate elements with zero and 1 second specified_

Creates a Vibrate element on the graph, allowing the user to specify the mobile app to vibrate a set number of seconds. This will be ignored in the web editor previewer. Time is specified in seconds

It is a good idea to keep use of this for key moments and not annoy your listeners with long vibrations of more than 2 seconds.

