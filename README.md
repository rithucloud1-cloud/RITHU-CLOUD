
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rithu Cloud</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #0b1020;
  color: white;
}
header {
  padding: 20px;
  background: #111a30;
  color: #60a5fa;
  font-size: 25px;
  font-weight: bold;
}
main {
  padding: 20px;
  max-width: 800px;
  margin: auto;
}
.card {
  background: #151f35;
  padding: 20px;
  border-radius: 15px;
  margin-bottom: 20px;
}
input, button {
  padding: 12px;
  margin: 6px 0;
  border-radius: 8px;
  border: none;
}
input {
  width: 95%;
  background: #253149;
  color: white;
}
button {
  background: #2563eb;
  color: white;
  cursor: pointer;
}
.file {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  align-items: center;
  padding: 12px;
  border-bottom: 1px solid #334155;
  flex-wrap: wrap;
}
a {
  color: #60a5fa;
}
#app {
  display: none;
}
</style>
</head>

<body>

<header>☁ Rithu Cloud</header>

<main>

<div class="card" id="login">
<h2>Login / Create Account</h2>

<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password">

<button onclick="signup()">Create Account</button>
<button onclick="loginUser()">Login</button>

<p id="message"></p>
</div>

<div id="app">

<div class="card">
<h2>Welcome to Rithu Cloud 🚀</h2>
<p id="userEmail"></p>
<button onclick="logoutUser()">Logout</button>
</div>

<div class="card">
<h2>Upload Files</h2>
<input type="file" id="fileInput" multiple>
<button onclick="uploadFiles()">Upload to Cloud</button>
<p id="uploadStatus"></p>
</div>

<div class="card">
<h2>My Cloud Files</h2>
<button onclick="loadFiles()">Refresh Files</button>
<div id="fileList"></div>
</div>

</div>

</main>

<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/12.7.0/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged
} from "https://www.gstatic.com/firebasejs/12.7.0/firebase-auth.js";

import {
  getStorage,
  ref,
  uploadBytes,
  listAll,
  getDownloadURL,
  deleteObject,
  getMetadata
} from "https://www.gstatic.com/firebasejs/12.7.0/firebase-storage.js";

// REPLACE WITH YOUR FIREBASE CONFIG

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const storage = getStorage(app);

window.signup = async function() {
  try {
    await createUserWithEmailAndPassword(
      auth,
      email.value,
      password.value
    );
    message.textContent = "Account created!";
  } catch (e) {
    message.textContent = e.message;
  }
};

window.loginUser = async function() {
  try {
    await signInWithEmailAndPassword(
      auth,
      email.value,
      password.value
    );
    message.textContent = "Login successful!";
  } catch (e) {
    message.textContent = e.message;
  }
};

window.logoutUser = async function() {
  await signOut(auth);
};

onAuthStateChanged(auth, user => {
  if (user) {
    login.style.display = "none";
    document.getElementById("app").style.display = "block";
    userEmail.textContent = user.email;
    loadFiles();
  } else {
    login.style.display = "block";
    document.getElementById("app").style.display = "none";
  }
});

window.uploadFiles = async function() {
  const user = auth.currentUser;
  const selectedFiles = fileInput.files;

  if (!user || selectedFiles.length === 0) {
    uploadStatus.textContent = "Select files first.";
    return;
  }

  uploadStatus.textContent = "Uploading...";

  try {
    for (const file of selectedFiles) {
      const safeName = Date.now() + "_" +
        file.name.replace(/[\/\\]/g, "_");

      const fileRef = ref(
        storage,
        `users/${user.uid}/files/${safeName}`
      );

      await uploadBytes(fileRef, file, {
        customMetadata: {
          originalName: file.name
        }
      });
    }

    uploadStatus.textContent = "Upload completed!";
    fileInput.value = "";
    loadFiles();

  } catch (e) {
    uploadStatus.textContent = e.message;
  }
};

window.loadFiles = async function() {
  const user = auth.currentUser;
  if (!user) return;

  const fileList = document.getElementById("fileList");
  fileList.textContent = "Loading files...";

  try {
    const folderRef = ref(
      storage,
      `users/${user.uid}/files`
    );

    const result = await listAll(folderRef);

    fileList.innerHTML = "";

    if (result.items.length === 0) {
      fileList.textContent = "No files uploaded.";
      return;
    }

    for (const item of result.items) {
      const metadata = await getMetadata(item);
      const url = await getDownloadURL(item);

      const row = document.createElement("div");
      row.className = "file";

      const name = document.createElement("span");
      name.textContent =
        metadata.customMetadata?.originalName || item.name;

      const download = document.createElement("a");
      download.href = url;
      download.target = "_blank";
      download.rel = "noopener";
      download.textContent = "Download";

      const del = document.createElement("button");
      del.textContent = "Delete";

      del.onclick = async () => {
        if (confirm("Delete this file?")) {
          await deleteObject(item);
          loadFiles();
        }
      };

      row.append(name, download, del);
      fileList.appendChild(row);
    }

  } catch (e) {
    fileList.textContent = e.message;
  }
};

</script>

</body>
</html>
