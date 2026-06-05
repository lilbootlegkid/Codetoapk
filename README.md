
apk-builder/
├─ server.js
├─ package.json
├─ public/
│  └─ index.html
└─ .github/
   └─ workflows/
      └─ build-apk.yml

{
  "name": "apk-builder",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "adm-zip": "^0.5.10",
    "express": "^4.18.2",
    "multer": "^1.4.5-lts.1"
  }
}

const express = require("express");
const multer = require("multer");
const AdmZip = require("adm-zip");
const { exec } = require("child_process");
const path = require("path");
const fs = require("fs");

const app = express();
const upload = multer({ dest: "uploads/" });

app.use(express.static("public"));
app.use("/downloads", express.static("downloads"));

app.post("/build", upload.single("codezip"), (req, res) => {
  if (!req.file) return res.send("No ZIP uploaded.");

  const id = Date.now().toString();
  const projectDir = path.join(__dirname, "builds", id);
  const downloadDir = path.join(__dirname, "downloads");

  fs.mkdirSync(projectDir, { recursive: true });
  fs.mkdirSync(downloadDir, { recursive: true });

  const zip = new AdmZip(req.file.path);
  zip.extractAllTo(projectDir, true);

  exec("chmod +x gradlew && ./gradlew assembleDebug", { cwd: projectDir }, (err) => {
    if (err) {
      return res.send("Build failed. ZIP must contain a valid Android Gradle project.");
    }

    const apkPath = findApk(projectDir);
    if (!apkPath) return res.send("APK not found.");

    const finalApk = path.join(downloadDir, `${id}.apk`);
    fs.copyFileSync(apkPath, finalApk);

    res.send(`<h2>APK Built</h2><a href="/downloads/${id}.apk">Download APK</a>`);
  });
});

function findApk(dir) {
  for (const file of fs.readdirSync(dir)) {
    const full = path.join(dir, file);
    if (fs.statSync(full).isDirectory()) {
      const found = findApk(full);
      if (found) return found;
    } else if (file.endsWith(".apk")) {
      return full;
    }
  }
  return null;
}

app.listen(3000, () => console.log("Running on http://localhost:3000"));

<!DOCTYPE html>
<html>
<head>
  <title>Code to APK Builder</title>
</head>
<body style="font-family:Arial;padding:40px;">
  <h1>Code to APK Builder</h1>
  <p>Upload a ZIP of a full Android Studio project.</p>

  <form action="/build" method="POST" enctype="multipart/form-data">
    <input type="file" name="codezip" accept=".zip" required>
    <br><br>
    <button type="submit">Build APK</button>
  </form>
</body>
</html>

name: Build APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Make Gradle executable
        run: chmod +x ./gradlew

      - name: Build APK
        run: ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: app/build/outputs/apk/debug/*.apk
