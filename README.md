# Browser-ai
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Browser AI</title>
  <style>
    :root {
      color-scheme: light dark;
      --bg: #fff; --text: #222; --muted: #666;
      --line: #e4e4e4; --user: #eee9fa; --accent: #7057c7;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #171717; --text: #eee; --muted: #aaa;
        --line: #333; --user: #302941; --accent: #aa97ff;
      }
    }
    * { box-sizing: border-box; }
    body {
      margin: 0; background: var(--bg); color: var(--text);
      font: 16px/1.55 system-ui, sans-serif;
    }
    header {
      height: 60px; display: flex; align-items: center;
      justify-content: space-between; padding: 0 22px;
      border-bottom: 1px solid var(--line);
    }
    .brand { font-weight: 700; }
    #status { color: var(--muted); font-size: .85rem; }
    main {
      width: min(760px, calc(100% - 28px)); height: calc(100vh - 60px);
      margin: auto; display: flex; flex-direction: column;
    }
    #chat { flex: 1; overflow-y: auto; padding: 26px 0 16px; }
    .welcome { text-align: center; padding: 12vh 10px 2rem; }
    .welcome h1 { margin: 0 0 8px; font-size: 2rem; }
    .welcome p { color: var(--muted); }
    .message {
      max-width: 86%; width: fit-content; margin: 16px 0;
      padding: 11px 15px; border-radius: 16px;
      white-space: pre-wrap; overflow-wrap: anywhere;
    }
    .user { margin-left: auto; background: var(--user); }
    .assistant { padding-left: 3px; }
    form {
      display: flex; gap: 8px; align-items: end;
      border: 1px solid var(--line); border-radius: 18px;
      padding: 8px; background: var(--bg);
    }
    textarea {
      flex: 1; min-height: 42px; max-height: 150px; resize: none;
      padding: 9px; border: 0; outline: 0;
      background: transparent; color: var(--text); font: inherit;
    }
    button {
      border: 0; border-radius: 12px; padding: 10px 15px;
      background: var(--accent); color: white; font: inherit;
      font-weight: 650; cursor: pointer;
    }
    button:disabled { opacity: .5; cursor: wait; }
    #clear {
      margin-top: 8px; padding: 5px 9px; color: var(--muted);
      background: transparent; border: 1px solid var(--line);
      font-size: .8rem;
    }
    .hint { text-align: center; color: var(--muted); font-size: .78rem; }
  </style>
</head>
<body>
  <header>
    <div class="brand">Browser AI</div>
    <div id="status">Model not loaded</div>
  </header>

  <main>
    <section id="chat" aria-live="polite">
      <div class="welcome" id="welcome">
        <h1>What can I help with?</h1>
        <p>The model runs on your device in this browser.</p>
      </div>
    </section>

    <form id="form">
      <textarea id="input" rows="1" placeholder="Message…" aria-label="Message" disabled></textarea>
      <button id="send" type="submit" disabled>Send</button>
    </form>
    <button id="clear" type="button">Clear conversation</button>
    <p class="hint">First use requires an internet connection to download the model.</p>
  </main>

  <script type="module">
    import { pipeline } from
      "https://cdn.jsdelivr.net/npm/@huggingface/transformers@3";

    const MODEL = "HuggingFaceTB/SmolLM2-360M-Instruct";
    const chat = document.querySelector("#chat");
    const form = document.querySelector("#form");
    const input = document.querySelector("#input");
    const send = document.querySelector("#send");
    const status = document.querySelector("#status");
    const welcome = document.querySelector("#welcome");
    const messages = [
      { role: "system", content: "You are a helpful, concise assistant." }
    ];

    let generator;
    let busy = false;

    function addBubble(text, role) {
      welcome.hidden = true;
      const bubble = document.createElement("div");
      bubble.className = `message ${role}`;
      bubble.textContent = text;
      chat.appendChild(bubble);
      chat.scrollTop = chat.scrollHeight;
      return bubble;
    }

    async function loadModel() {
      try {
        status.textContent = "Downloading/loading model…";
        generator = await pipeline("text-generation", MODEL, {
          device: "webgpu"
        });
        status.textContent = "Ready";
        input.disabled = false;
        send.disabled = false;
        input.focus();
      } catch (error) {
        console.error(error);
        status.textContent = "Could not load model; trying CPU…";

        try {
          generator = await pipeline("text-generation", MODEL);
          status.textContent = "Ready (CPU)";
          input.disabled = false;
          send.disabled = false;
          input.focus();
        } catch (cpuError) {
          console.error(cpuError);
          status.textContent = "Model failed to load. Check your connection/browser.";
        }
      }
    }

    form.addEventListener("submit", async event => {
      event.preventDefault();
      const text = input.value.trim();
      if (!text || !generator || busy) return;

      busy = true;
      input.value = "";
      input.style.height = "auto";
      addBubble(text, "user");
      messages.push({ role: "user", content: text });

      const answerBubble = addBubble("Thinking…", "assistant");
      input.disabled = true;
      send.disabled = true;
      status.textContent = "Generating…";

      try {
        const prompt = generator.tokenizer.apply_chat_template(messages, {
          tokenize: false,
          add_generation_prompt: true
        });

        const result = await generator(prompt, {
          max_new_tokens: 180,
          do_sample: true,
          temperature: 0.7,
          return_full_text: false
        });

        const answer = result[0].generated_text.trim() || "No reply generated.";
        answerBubble.textContent = answer;
        messages.push({ role: "assistant", content: answer });
        status.textContent = "Ready";
      } catch (error) {
        console.error(error);
        answerBubble.textContent = "Generation failed: " + error.message;
        messages.pop();
        status.textContent = "Generation error";
      } finally {
        busy = false;
        input.disabled = false;
        send.disabled = false;
        input.focus();
      }
    });

    document.querySelector("#clear").addEventListener("click", () => {
      messages.splice(1);
      chat.querySelectorAll(".message").forEach(bubble => bubble.remove());
      welcome.hidden = false;
      input.focus();
    });

    input.addEventListener("keydown", event => {
      if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        form.requestSubmit();
      }
    });

    input.addEventListener("input", () => {
      input.style.height = "auto";
      input.style.height = Math.min(input.scrollHeight, 150) + "px";
    });

    loadModel();
  </script>
</body>
</html>
