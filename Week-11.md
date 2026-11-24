# Field notes
For this project, I decided to make a small collection of four films that I really like: *10 Things I Hate About You*, *The Grand Budapest Hotel*, *From Up on Poppy Hill*, and *Akira*.
I wanted the website to feel like a personal film diary rather than just a page showing statistics. For each movie, I included its poster, title, director, a short synopsis, and a comparison between my rating and its Letterboxd rating. I thought it would be interesting to see how my opinions compare to the ratings of other people.
I originally planned to keep all the movie information in a CSV file and have JavaScript load it into the website. However, I had quite a few problems getting the CSV to load properly, and I was spending more time trying to fix that than actually working on the website.
In the end, I decided to scrap the CSV and put all the movie data directly into an array.

I used JavaScript to make the numbered buttons work. When someone clicks on a different number, the information on the page changes to show the selected movie. This meant I didn't have to make four separate pages.
I also used JavaScript to calculate the rating bar lengths. Since the ratings are out of 5, I divided each rating by 5 and multiplied it by 100 to get a percentage. This makes it easier to compare the ratings visually.
For the design, I went with a cream, beige and brown color palette. I wanted it to have a slightly nostalgic feeling and look more like a personal collection than a typical website or data dashboard.
The numbered buttons at the top let people move between the movies, and the rating bars make it easy to see the difference between my rating and the Letterboxd rating without having to compare the numbers on their own.
I had some trouble getting the rating bars to display at the correct lengths and making the overall layout fit the screen properly. I had to make a few changes to the CSS to get the background, spacing and layout closer to what I wanted.

### Link
[Page](https://et2882-stack.github.io/front-end-web/week_11/index.html)

### Final proposal
[Presentation](https://www.figma.com/deck/gqji2ST23cAm1rjGFVZ9Es)