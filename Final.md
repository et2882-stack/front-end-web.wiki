# Field Notes – Pixel Desktop Portfolio
### 1. Website Structure
I built my portfolio using HTML, CSS and JavaScript. I wanted it to look like a pixel-art computer desktop where users can open different windows to view my work.
The main files are:
- index.html – Main desktop layout and icons.
- style.css – Colours, fonts, window designs and styling.
- desktop.js – Controls the interactive windows.
- gallery.html, works.html, about-me.html and music.html – Content for each window.
- music.csv – Stores the song titles, artists and MP3 filenames.
### 2. Making the Windows Movable
I used JavaScript pointer events to make the windows draggable. When someone clicks and holds a window's title bar, the code records the mouse's starting position and the window's position.
As the mouse moves, JavaScript calculates the difference and updates the window's CSS left and top values. I also used a clamp() function to stop windows from being dragged outside the desktop.
### 3. Making the Windows Resizable
I added eight resize handles around each window using JavaScript. These allow users to resize the windows from the sides and corners.
When a handle is dragged, the code calculates the change in width and height and updates the window's size. I also added minimum size limits so the windows cannot become too small.
### 4. Using the CSV File
I used a CSV file called music.csv to store my playlist information instead of manually adding every song into the HTML.
It contains three columns: song title, artist and MP3 filename.
I used JavaScript's fetch() function to load the CSV, and a parseCSV() function to read the information and turn it into usable data.
The renderPlaylist() function then creates the song list automatically. This means I can add more songs by putting their MP3 files in the music folder and adding their information to the CSV, without having to rewrite the HTML.
### 5. Making the Music Player Work
I used an HTML audio element and JavaScript to control the music. The play, pause, previous and next buttons interact with the audio element to control playback.
I also added a progress bar that updates as the song plays. It uses the audio's current playback time and total duration to calculate how much of the bar should be filled in pink. Users can also drag the slider to skip to a different part of the song.
### 6. Opening and Managing Windows
I used JavaScript to load each application's HTML file when its desktop icon is clicked. I also used a Map called openWindows to keep track of open windows and prevent the same application from opening multiple times.
Users can minimize windows to the dock, restore them by clicking their dock icon, or close them completely. I used z-index to make sure the most recently clicked window appears on top.

## Presentation Link
[Presentation](https://www.figma.com/deck/gqji2ST23cAm1rjGFVZ9Es)

## Published Site Link
[Portfolio](https://et2882-stack.github.io/Retro-Portfolio/)

## Github Repository Link
[Github](https://github.com/et2882-stack/Retro-Portfolio)

# Final Field Notes
I learned a lot about how to bring my ideas as a designer to the web experience. Taking my ideas from figma to being able to develop those experiences for myself felt very satisfying. My favorite part about front end web definitely has to be the html aspect. I get to decide the structure of the site based on my sitemaps and wireframes. CSS will definitely be a more difficult aspect, sometimes my instructions for one element overwrites another, and it is a difficult problem to solve. 
While learning javascript, I had fun using math for my final. using the posiiton of mouse to decide where the css would displaying each window was a fun method of bringing my site to life. Using CSV/JSON and APIs to communicate with information elsewhere and incorporate it into my websites was also a huge learning experience for me, and I'd love to apply to other web-design work in the future.
I learned a lot about my classmates different learning styles as well as their ideas. So far at IMA I don't think I've really understood what my classmates truly like until this class. We're given the same material but we choose to construct websites that are so vastly different and I love how skilled they all were and challenged me to get better and really strengthen my design thinking.