# Button Loading Animation Project

This is a simple login form project that I built while learning HTML, CSS, and JavaScript. The main feature is a submit button that shows a loading animation when clicked and clears the form after a short delay.

## What I Learned

While building this project, I practiced several important web development concepts:

### HTML
- Creating a basic form with input fields for username and password
- Using the "required" attribute to make fields mandatory
- Structuring a page with div containers and form elements
- Linking external CSS and JavaScript files

### CSS
- Centering content on the page using flexbox
- Styling buttons with hover effects and rounded corners
- Creating a spinning loader animation using keyframes
- Using classes to control when elements appear or change style

### JavaScript
- Selecting HTML elements using getElementById
- Listening for button clicks with addEventListener
- Preventing multiple clicks by disabling the button
- Showing and hiding elements by changing their display property
- Using setTimeout to delay actions
- Clearing form fields with the reset method

## How the Project Works

When you type a username and password and click the Submit button, three things happen:

1. The button becomes disabled so you cannot click it again while it is processing.
2. A small spinning circle appears next to the Submit text to show that something is happening.
3. After two seconds, the button re-enables, the spinner disappears, and the form clears automatically.

This creates a smooth user experience and prevents accidental double submissions.

## Files in This Project

- index.html - Contains the structure of the form and page
- style.css - Contains all the styling and animations
- script.js - Contains the JavaScript that makes the button interactive

## How to Use This Project

1. Save all three files in the same folder.
2. Open the index.html file in any web browser.
3. Type something in the username and password fields.
4. Click the Submit button to see the loading animation in action.

## Code Explanation

### The HTML Button Structure

The button contains both the Submit text and a div for the loader. The loader div starts hidden and only appears when JavaScript tells it to.

### The CSS Loader Animation

The loader is created using borders. One side of the border is a different color, and the animation makes it spin continuously. The keyframes rule defines how the rotation happens over time.

### The JavaScript Logic

When the button is clicked, the script disables the button to block further clicks, shows the loader by changing its display property from none to inline-block, waits two seconds, then hides the loader and clears the form.

## Challenges I Faced

I had a few bugs along the way. I typed getElementByTd instead of getElementById, which broke the script. I also forgot to include the loader div inside the button at first. Fixing these small mistakes helped me understand how careful I need to be with spelling and structure.

## What I Would Add Next

If I continue working on this project, I would like to:
- Add actual form validation to check if the username and password meet certain rules
- Connect it to a backend server for real login functionality
- Show error messages if the submission fails
- Make the loading time match a real network request instead of a fixed delay

## Final Thoughts

This was a good beginner project because it combines all three core web technologies in a small, manageable example. Understanding how the button, the loader, and the timing work together helped me see how JavaScript controls user interactions.

Feel free to use this code as a starting point for your own projects.