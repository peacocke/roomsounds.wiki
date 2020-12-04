# Proposal for roomsounds Product
## Outcome Statement
When researching about music players, I had discovered the opportunity of when and what music to play. Typically a second hand thought and half a minute of deciding music, I had found myself always going to two playlists 'good songs' and 'calm songs'. But I knew that a lot of these songs were not appropriate for the situation. I plan to solve this opportunity by the use of raspberry pi, minimal electronics, and python code to create a music player that would automatically decide what kind of music should be played based on user defined tags. For example, entering a room when it is raining and the afternoon could trigger all songs with tags rain and afternoon. Or focused music with the tags focus. Being able to have many playlists or even a 'pick and mix' of many tags could mean the feeling of being able to relax once at home more comforting. Previous iterations of this idea typically kept to one song or a playlist, but a dynamic playlist would make the enjoyment of songs significantly better.

## End Users
The end users for this proposed outcome is intuitive music listeners. These are the users appropriate for the proposal as some set up will be required for this to function as well as the passion for music that would be rewarded when the whole system is correctly set up.

## Requirements
The following requirements are necessary for the product to function as stated in the outcome statement.

Monitoring      | Have a method active to tell when entering a room

Conditions      | Tell what kind of conditions are for selecting music

Room activity   | Knowing when a person has entered or left the room for starting and stopping music

Music Player    | Playing songs when needed to

Speakers        | For being able to listen to these songs

## Specifications
To meet these requirements, the following specifications will be in place.

Always on PC    | This should be a light weight PC that lets the user leave it on for checking when they enter

Clock, Weather  | Being able to check against accurate clock and weather data means being able to use this information for tags

Door activity   | Bedrooms tend to be single door, so entering that door means leaving the same door, so can be used to tell when someone is inside
A second switch like IR could also be used to tell whether the user is entering or leaving their room too

Music Modules   | Certain libraries feature music playing capabilities, so taking advantage of those features will make these easier

## Resources
For the specifications and project to be created, the following is required.

Raspberry Pi    | A small computer that uses little power and is configurable but also is able to constantly stay on for monitoring

Reed Switches   | Magnetic, contactless switches that taking input from only one side. Typically used for security for open doors but also applies

##### Following Python Libraries as well as Python 3
time            | Able to get an accurate reading of the current local time

[WeatherAPI](https://stackoverflow.com/questions/1474489/python-weather-api)      | Getting current weather data

PyGame          | Using music module `mixer`, songs can be played