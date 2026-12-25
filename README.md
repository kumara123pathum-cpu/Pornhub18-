# Pornhub18-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pornhub18+ | Video Entertainment</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: #101010;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    background: #191919;
    padding: 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 5;
}

.logo {
    color: #ff3030;
    font-size: 27px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 10px;
    font-size: 13px;
}

.hero {
    padding: 35px 18px;
    text-align: center;
    background: linear-gradient(135deg,#301010,#111);
}

.hero h1 {
    font-size: 32px;
}

.hero p {
    color: #ccc;
}

.container {
    padding: 18px;
    max-width: 1100px;
    margin: auto;
}

input, select {
    background: #252525;
    color: white;
    border: 1px solid #444;
    border-radius: 7px;
    padding: 13px;
    width: 100%;
    margin: 8px 0;
}

button {
    background: #e62929;
    color: white;
    padding: 12px 18px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    margin: 5px 0;
}

button:hover {
    background: #b91c1c;
}

.video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(145px,1fr));
    gap: 14px;
}

.video-card {
    background: #202020;
    border-radius: 9px;
    overflow: hidden;
}

.video-card video {
    width: 100%;
    display: block;
    background: black;
}

.video-info {
    padding: 12px;
}

.video-info h3 {
    font-size: 15px;
    margin: 4px 0 10px;
}

.video-info p {
    color: #aaa;
    font-size: 12px;
}

.player-box, .upload-box {
    background: #202020;
    border-radius: 10px;
    padding: 15px;
    margin: 15px 0;
}

#mainPlayer {
    width: 100%;
    background: black;
}

.hidden {
    display: none !important;
}

footer {
    background: #191919;
    padding: 25px;
    text-align: center;
    color: #aaa;
    margin-top: 35px;
    font-size: 13px;
}

/* Age verification */

#ageGate {
    position: fixed;
    inset: 0;
    background: #080808;
    z-index: 100;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.age-content {
    background: #202020;
    padding: 25px;
    text-align: center;
    border-radius: 12px;
    max-width: 380px;
}

.age-content h1 {
    color: #ff3030;
}

@media(max-width:400px) {
    nav a {
        font-size: 11px;
        margin-left: 5px;
    }
}
</style>
</head>

<body>

<!-- AGE VERIFICATION -->

<div id="ageGate">
    <div class="age-content">
        <h1>Pornhub18+</h1>
        <h2>Age Verification</h2>
        <p>This website is intended for adults aged 18 or older.</p>
        <p>Are you 18 years old or older?</p>
        <button onclick="enterSite()">Yes, I am 18+</button>
        <button onclick="leaveSite()">No, Exit</button>
    </div>
</div>

<!-- HEADER -->

<header>
    <div class="logo">Pornhub18+</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#gallery">Videos</a>
        <a href="#upload">Upload</a>
    </nav>
</header>

<!-- HOME -->

<section class="hero" id="home">
    <h1>Welcome to Pornhub18+</h1>
    <p>Your Video Entertainment Platform</p>
    <button onclick="goGallery()">Explore Videos</button>
</section>

<!-- VIDEO PLAYER -->

<div class="container" id="playerSection">

    <h2>▶ Featured Video</h2>

    <div class="player-box">

        <video id="mainPlayer" controls playsinline>
        </video>

        <h3 id="playerTitle">Select a video</h3>

        <p id="playerDescription">
            Choose a video from the gallery.
        </p>

    </div>
</div>

<!-- GALLERY -->

<section class="container" id="gallery">

    <h2>🎬 Video Gallery</h2>

    <input
        type="search"
        id="search"
        placeholder="Search videos..."
        oninput="renderVideos()"
    >

    <select id="category" onchange="renderVideos()">
        <option value="all">All Categories</option>
        <option value="Entertainment">Entertainment</option>
        <option value="Nature">Nature</option>
        <option value="Movies">Movies</option>
    </select>

    <div class="video-grid" id="videoGrid"></div>

</section>

<!-- UPLOAD -->

<section class="container" id="upload">

    <h2>📤 Add Your Video</h2>

    <div class="upload-box">

        <h3>Upload Local Video</h3>

        <input
            type="text"
            id="localTitle"
            placeholder="Enter video title"
        >

        <input
            type="file"
            id="localFile"
            accept="video/mp4,video/webm"
        >

        <button onclick="uploadLocal()">
            Add Video
        </button>

        <p id="uploadStatus"></p>

        <hr>

        <h3>Add External Video URL</h3>

        <input
            type="text"
            id="externalTitle"
            placeholder="Video title"
        >

        <input
            type="url"
            id="externalURL"
            placeholder="HTTPS direct video URL"
        >

        <button onclick="addExternal()">
            Add Video Link
        </button>

        <p id="externalStatus"></p>

    </div>

</section>

<footer>
    <h2>Pornhub18+</h2>
    <p>Video Entertainment Platform</p>
    <p>© 2026 Pornhub18+. All rights reserved.</p>
</footer>

<script>

// AGE VERIFICATION

function enterSite() {
    sessionStorage.setItem("ageVerified", "yes");
    document.getElementById("ageGate").classList.add("hidden");
}

function leaveSite() {
    document.body.innerHTML =
    "<h2 style='text-align:center;margin-top:100px'>Access denied.</h2>";
}

if(sessionStorage.getItem("ageVerified") === "yes") {
    document.getElementById("ageGate").classList.add("hidden");
}

// VIDEO DATA

let videos = [
    {
        title: "Big Buck Bunny",
        category: "Entertainment",
        url: "https://www.w3schools.com/html/mov_bbb.mp4"
    },
    {
        title: "Beautiful Flowers",
        category: "Nature",
        url: "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4"
    }
];

// GALLERY

function renderVideos() {

    const grid = document.getElementById("videoGrid");

    const search = document.getElementById("search")
        .value.toLowerCase();

    const category = document.getElementById("category").value;

    grid.innerHTML = "";

    const filtered = videos.filter(video => {

        return video.title.toLowerCase().includes(search) &&
        (category === "all" || video.category === category);

    });

    if(filtered.length === 0) {
        grid.innerHTML = "<p>No videos found.</p>";
        return;
    }

    filtered.forEach((video,index) => {

        const card = document.createElement("div");
        card.className = "video-card";

        const player = document.createElement("video");
        player.src = video.url;
        player.controls = true;
        player.preload = "metadata";
        player.playsInline = true;

        const info = document.createElement("div");
        info.className = "video-info";

        const title = document.createElement("h3");
        title.textContent = video.title;

        const categoryText = document.createElement("p");
        categoryText.textContent = video.category;

        const button = document.createElement("button");
        button.textContent = "Play Video";

        button.onclick = () => playVideo(index);

        info.append(title,categoryText,button);
        card.append(player,info);
        grid.appendChild(card);

    });
}

// MAIN PLAYER

function playVideo(index) {

    const video = videos[index];

    const player = document.getElementById("mainPlayer");

    player.src = video.url;

    document.getElementById("playerTitle").textContent =
        video.title;

    document.getElementById("playerDescription").textContent =
        video.category;

    player.load();

    document.getElementById("playerSection")
        .scrollIntoView({behavior:"smooth"});

}

// LOCAL VIDEO UPLOAD PREVIEW

function uploadLocal() {

    const file = document.getElementById("localFile").files[0];

    const title = document.getElementById("localTitle").value.trim();

    const status = document.getElementById("uploadStatus");

    if(!file || !title) {
        status.textContent = "Enter a title and select a video.";
        return;
    }

    if(!["video/mp4","video/webm"].includes(file.type)) {
        status.textContent = "Only MP4 and WebM files allowed.";
        return;
    }

    if(file.size > 100 * 1024 * 1024) {
        status.textContent = "Maximum file size is 100 MB.";
        return;
    }

    const url = URL.createObjectURL(file);

    videos.push({
        title:title,
        category:"Movies",
        url:url,
        local:true
    });

    renderVideos();

    status.textContent = "Video added to this session!";

    document.getElementById("localTitle").value = "";
    document.getElementById("localFile").value = "";

}

// EXTERNAL VIDEO URL

function addExternal() {

    const title = document.getElementById("externalTitle").value.trim();

    const url = document.getElementById("externalURL").value.trim();

    const status = document.getElementById("externalStatus");

    if(!title || !url) {
        status.textContent = "Enter title and video URL.";
        return;
    }

    try {

        const parsed = new URL(url);

        if(parsed.protocol !== "https:") {
            status.textContent = "Only HTTPS URLs are allowed.";
            return;
        }

    } catch(error) {
        status.textContent = "Invalid URL.";
        return;
    }

    if(!/\.(mp4|webm)(\?.*)?$/i.test(url)) {
        status.textContent =
        "Please use a direct MP4 or WebM video URL.";
        return;
    }

    videos.push({
        title:title,
        category:"Entertainment",
        url:url
    });

    renderVideos();

    status.textContent = "Video link added!";

    document.getElementById("externalTitle").value = "";
    document.getElementById("externalURL").value = "";

}

// NAVIGATION

function goGallery() {
    document.getElementById("gallery")
    .scrollIntoView({behavior:"smooth"});
}

// INITIALIZE

renderVideos();

</script>

</body>
</html>
