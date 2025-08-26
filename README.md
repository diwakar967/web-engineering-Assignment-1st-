# web-engineering-Assignment-1st-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My College Assignment</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #4facfe, #00f2fe);
      color: #fff;
      text-align: center;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    header {
      font-size: 2.5rem;
      font-weight: bold;
      margin-bottom: 10px;
    }

    p {
      font-size: 1.2rem;
      max-width: 700px;
      margin-bottom: 15px;
    }

    .btn {
      display: inline-block;
      padding: 12px 25px;
      background: #fff;
      color: #0078ff;
      font-weight: bold;
      text-decoration: none;
      border-radius: 30px;
      transition: 0.3s;
      margin-top: 10px;
    }

    .btn:hover {
      background: #0078ff;
      color: #fff;
    }

    footer {
      margin-top: 30px;
      font-size: 0.9rem;
    }

    .info-box {
      background: rgba(255, 255, 255, 0.15);
      padding: 20px;
      border-radius: 12px;
      margin-top: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
      text-align: left;
      max-width: 600px;
    }

    .info-box h2 {
      margin-bottom: 10px;
      color: #ffeb3b;
    }

    .info-box p {
      margin: 5px 0;
      font-size: 1rem;
    }
  </style>
</head>
<body>
  <header>✨ My First Web Page ✨</header>
  <p>
    Hello! This is my HTML + CSS assignment webpage.  
    I created this page to showcase my skills in web design.  
    Hope you like it! 🚀
  </p>

  <div class="info-box">
    <h2>About Me</h2>
    <p><b>Name:</b> Diwakar Gautam</p>
    <p><b>Class:</b> 5B.Tech.CSE B1</p>
    <p><b>College:</b> AKS University</p>
    <p><b>Mobile:</b> 9685209816</p>
    <p><b>Email:</b> diwakargautam967@gmail.com</p>
    <p><b>Address:</b> Satna Serganj</p>
    <p><b>Interest:</b> Reading Books 📚</p>
    <p>I love reading books because they help me learn new ideas, improve knowledge, and grow personally.  
       Reading inspires me and makes me more creative every day. ✨</p>
  </div>

  <a href="mailto:diwakargautam967@gmail.com" class="btn">Contact Me</a>

  <footer>Made with ❤️ by Diwakar Gautam</footer>
</body>
</html>
