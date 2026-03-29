---
title: "FAQ"
url: "/faq"
description: "An interactive FAQ and chat page for Jay Tech readers."
summary: "Interactive FAQ"
ShowToc: false
---

# Chat with Me

<style>
  #chat {
    background-color: #f4f4f4;
    max-width: 100%;
    margin: 20px auto;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  }

  #userInput {
    width: calc(100% - 100px);
    padding: 10px;
    margin-right: 10px;
    border: 1px solid #ddd;
    border-radius: 5px;
  }

  #sendButton {
    padding: 10px 15px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
  }

  #sendButton:hover {
    background-color: #0056b3;
  }

  .message {
    margin-bottom: 10px;
    padding: 10px;
    border-radius: 5px;
  }

  .user-message {
    background-color: #007bff;
    color: white;
    text-align: right;
  }

  .assistant-message {
    background-color: #e9ecef;
    color: #333;
  }
</style>

<div id="chat">
  <div id="responses"></div>
  <div id="loadingIndicator" style="display: none;">Loading...</div>
  <input type="text" id="userInput" placeholder="Ask a question">
  <button id="sendButton" onclick="ask()">Send</button>
  <input type="hidden" id="threadId">
</div>

<script>
    document.getElementById('userInput').addEventListener('keypress', function(event) {
        if (event.keyCode === 13) {
            event.preventDefault();
            ask();
        }
    });

    async function ask() {
        const responses = document.getElementById('responses');
        const message = document.getElementById('userInput').value;
        const threadIdInput = document.getElementById('threadId');

        if (!message.trim()) return;
        loadingIndicator.style.display = 'block';

        try {
            const requestBody = { message: message };
            if (threadIdInput.value) {
                requestBody.threadId = threadIdInput.value;
            }

            const response = await fetch('https://us-central1-jay-cloud-405910.cloudfunctions.net/openai_assistant', {
                method: 'POST',
                headers: {
                    'Accept': '*/*',
                    'Accept-Encoding': 'gzip, deflate, br',
                    'Connection': 'keep-alive',
                    'Content-Type': 'application/json',
                    'User-Agent': 'Mozilla/5.0'
                },
                body: JSON.stringify(requestBody)
            });

            const data = await response.json();
            const assistantMessage = data.message;
            document.getElementById('threadId').value = data.thread_id;

            if (assistantMessage) {
                responses.innerHTML += `<div class="message user-message"><strong>You:</strong> ${message}</div>`;
                responses.innerHTML += `<div class="message assistant-message"><strong>Assistant:</strong> ${assistantMessage}</div>`;
            }

            if (data.threadId) {
                threadIdInput.value = data.threadId;
            }
        } catch (error) {
            console.error('Error:', error);
        }

        document.getElementById('userInput').value = '';
        responses.scrollTop = responses.scrollHeight;
        loadingIndicator.style.display = 'none';
    }
</script>
