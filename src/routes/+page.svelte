<script>
    let title = "";
    let body = "";
  
    async function notify() {
      let permission = Notification.permission;
  
      if (permission !== "granted") {
        permission = await Notification.requestPermission();
      }
  
      if (Notification.permission === "granted") {
        new Notification(title || "No title", {
          body: body || "No message",
        });
      }
    }
  </script>
  
  <div class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-b from-blue-50 to-blue-100 p-6">
    <h1 class="text-4xl font-bold italic text-gray-800 border-b-2 border-blue-300 pb-2 mb-6 font-mono text-center">
      Notification
    </h1>
  
    <input
      bind:value={title}
      placeholder="Notification Title"
      class="w-full max-w-md mb-4 p-4 rounded-lg shadow-md border-l-4 border-blue-600 bg-blue-50 text-blue-900 italic focus:outline-none focus:ring-2 focus:ring-blue-400"
    />
  
    <textarea
      bind:value={body}
      rows="4"
      placeholder="Notification Body"
      class="w-full max-w-md mb-4 p-4 rounded-lg shadow-md border-l-4 border-blue-600 bg-blue-50 text-blue-900 italic focus:outline-none focus:ring-2 focus:ring-blue-400"
    ></textarea>
  
    <button
      on:click={notify}
      class="w-full max-w-md bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg p-4 shadow-md transition-colors duration-200"
    >
      Show Notification
    </button>
  </div>
  