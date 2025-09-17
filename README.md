# My-New-Project
Building AI Course Project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Simple AI Chatbot</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f4f4f9; text-align: center; }
    #chatbox { width: 400px; height: 400px; border: 1px solid #ccc; margin: 20px auto; padding: 10px; overflow-y: scroll; background: white; }
    .user { text-align: right; color: blue; margin: 5px; }
    .bot { text-align: left; color: green; margin: 5px; }
    #input { width: 300px; padding: 8px; }
    button { padding: 8px 15px; }
  </style>
</head>
<body>
  <h2>My AI Chatbot</h2>
  <div id="chatbox"></div>
  <input type="text" id="input" placeholder="Type your message...">
  <button onclick="sendMessage()">Send</button>

  <script src="chatbot.js"></script>
</body>
</html>
