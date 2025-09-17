# Images-Multimedia-Intro-to-CSS-JavaScript


##  Webpage with CSS and JavaScript Example

This is a basic example demonstrating how HTML, CSS, and JavaScript work together to create a styled, interactive webpage.

### Features:

* **HTML** provides the page structure with a heading, a paragraph, and a button.
* **CSS** styles the text, button, and page layout.
* **JavaScript** adds interactivity by changing the paragraph text and color when the button is clicked.

### How to Use:

1. Copy the code from `index.html` below.
2. Save it as `index.html` on your computer.
3. Open the file in any modern web browser (Chrome, Firefox, Edge, Safari).
4. Click the button to see the text change and color update.

---

# Code: index.html

```html
<!DOCTYPE html>
<html>
<head>
  <title>Intro to CSS & JavaScript</title>
  <style>
    /* CSS: Styling */
    body {
      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
      text-align: center;
      margin-top: 50px;
    }

    h1 {
      color: #333;
    }

    #message {
      font-size: 20px;
      color: blue;
      margin: 20px;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background-color: #45a049;
    }
  </style>
</head>
<body>

  <h1>Welcome to My Web Page</h1>
  <p id="message">Click the button to change this text!</p>
  <button onclick="changeText()">Click Me</button>

  <script>
    // JavaScript: Interactivity
    function changeText() {
      const message = document.getElementById("message");
      message.innerHTML = " You clicked the button!";
      message.style.color = "green";
    }
  </script>

</body>
</html>
