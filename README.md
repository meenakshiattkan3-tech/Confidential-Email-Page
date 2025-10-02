# Confidential-Email-Page
This project is a Confidential Email Page built with HTML5 and CSS3. It demonstrates how to style an email layout with confidential labels, blurred text, and formatting rules while meeting specific user stories
** start of index.html **

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Confidential Email</title>
  <style>
    /* Main email container */
    #email {
      padding: 50px;
      margin-top: 50px;
      width: 500px;
      border: 2px solid black;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
      background-color: #f9f9f9;
    }

    /* Confidential and Top Secret labels */
    #confidential, #top-secret {
      display: inline-block;
      padding: 10px;
      margin-left: 10px;
      border: 2px solid red;
      font-weight: bold;
      color: red;
      background: #fff;
      transform: rotate(-5deg);
    }

    #top-secret {
      border: 2px solid blue;
      color: blue;
      transform: rotate(5deg);
    }

    /* Blurred text */
    .blurred {
      filter: blur(3px);
    }
  </style>
</head>
<body>
  <main id="email">
    <div id="confidential">CONFIDENTIAL</div>
    <div id="top-secret">TOP SECRET</div>

    <p>
      Dear <span class="blurred">John Doe</span>, this is a strictly 
      <span class="blurred">confidential</span> message containing 
      <span class="blurred">sensitive data</span>.
    </p>

    <p>
      Please do not share this email with anyone outside the 
      <span class="blurred">authorized department</span>.
    </p>

    <p>
      All violations will result in 
      <span class="blurred">strict penalties</span>.
    </p>
  </main>
</body>
</html>


** end of index.html **

** start of styles.css **



** end of styles.css **

