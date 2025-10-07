
from flask import Flask, request, jsonify
from datetime import datetime

app = Flask(_name_)

# simple in-memory "database"
messages = [
    {"id": 1, "name": "Admin", "text": "Welcome to OurWish Demo!", "time": "2025-10-07T00:00:00"}
]

# serve a full HTML page directly
@app.route("/")
def index():
    return """
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>OurWish — Single File Fullstack</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f5f7fb; padding:20px; }
    .container { max-width:700px; margin:0 auto; background:#fff; padding:20px; border-radius:12px; box-shadow:0 4px 20px rgba(0,0,0,0.1); }
    h1 { margin:0 0 10px; }
    .lead { color:#666; margin-bottom:20px; }
    input, textarea { width:100%; padding:10px; margin-bottom:8px; border-radius:8px; border:1px solid #ddd; }
    button { background:#2d6cdf; color:#fff; border:none; padding:10px 15px; border-radius:8px; cursor:pointer; }
    ul { list-style:none; padding:0; }
    li { background:#f9fbff; border:1px solid #eee; padding:12px; border-radius:8px; margin-bottom:8px; }
    .time { color:#888; font-size:12px; margin-left:5px; }
    .text { margin-top:6px; white-space:pre-wrap; }
  </style>
</head>
<body>
  <div class="container">
    <h1>OurWish — Fullstack Demo</h1>
    <p class="lead">Frontend + Backend in one file</p>

    <h2>Leave a message</h2>
    <input id="name" placeholder="Your name (optional)" />
    <textarea id="text" placeholder="Write a message..."></textarea>
    <button id="send">Send</button>
    <div id="status"></div>

    <h2>Messages</h2>
    <ul id="messages-list"></ul>
  </div>

<script>
async function fetchMessages(){
  const res = await fetch('/api/messages');
  const j = await res.json();
  if (j.status === 'success'){
    const ul = document.getElementById('messages-list');
    ul.innerHTML = '';
    j.messages.slice().reverse().forEach(m => {
      const li = document.createElement('li');
      li.innerHTML = `<strong>${escapeHtml(m.name)}</strong> 
                      <span class="time">(${new Date(m.time).toLocaleString()})</span>
                      <div class="text">${escapeHtml(m.text)}</div>`;
      ul.appendChild(li);
    });
  }
}

function escapeHtml(s){
  return (s || '').replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;');
}

document.getElementById('send').addEventListener('click', async () => {
  const name = document.getElementById('name').value;
  const text = document.getElementById('text').value;
  const status = document.getElementById('status');
  status.textContent = 'Sending...';
  try {
    const res = await fetch('/api/messages', {
      method: 'POST',
      headers: {'Content-Type':'application/json'},
      body: JSON.stringify({name, text})
    });
    const j = await res.json();
    if (res.ok) {
      status.textContent = 'Saved!';
      document.getElementById('text').value = '';
      fetchMessages();
    } else {
      status.textContent = j.message || 'Error';
    }
  } catch (e){
    status.textContent = 'Network error';
  }
  setTimeout(()=> status.textContent = '', 2000);
});

fetchMessages();
setInterval(fetchMessages, 10000);
</script>
</body>
</html>
"""

@app.route("/api/messages", methods=["GET"])
def get_messages():
    return jsonify({"status": "success", "messages": messages})

@app.route("/api/messages", methods=["POST"])
def post_message():
    data = request.json or {}
    name = data.get("name", "Anonymous")
    text = data.get("text", "").strip()
    if not text:
        return jsonify({"status": "error", "message": "Text required"}), 400
    new_id = (messages[-1]["id"] + 1) if messages else 1
    item = {
        "id": new_id,
        "name": name,
        "text": text,
        "time": datetime.utcnow().isoformat()
    }
    messages.append(item)
    return jsonify({"status": "success", "message": "Saved", "item": item}), 201

if _name_ == "_main_":
    app.run(debug=True)
