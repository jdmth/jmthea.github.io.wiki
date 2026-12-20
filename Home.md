
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Letter</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    font-family: Georgia, serif;
    background: #fff4ce;
    color: #70512f;
    overflow-x: hidden;
}

.opening {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    padding: 30px 15px;
    transition: opacity 1s ease;
}

.envelope {
    width: 300px;
    height: 200px;
    position: relative;
    background: #e9b94e;
    border-radius: 5px;
    cursor: pointer;
    box-shadow: 0 12px 30px #a77c3840;
    z-index: 5;
}

.envelope::before {
    content: "";
    position: absolute;
    inset: 0;
    background: #f5d17b;
    clip-path: polygon(0 0, 50% 58%, 100% 0);
    z-index: 4;
    transform-origin: top;
    transition: transform 1s ease;
}

.envelope::after {
    content: "";
    position: absolute;
    inset: 0;
    background: #e5ad3d;
    clip-path: polygon(0 100%, 50% 48%, 100% 100%);
    z-index: 3;
}

.flap {
    position: absolute;
    inset: 0;
    background: #f8d98d;
    clip-path: polygon(0 0, 50% 55%, 100% 0);
    transform-origin: top;
    transition: transform 1s ease;
    z-index: 6;
}

.seal {
    position: absolute;
    width: 48px;
    height: 48px;
    background: #b77b38;
    border-radius: 50%;
    top: 75px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 7;
    display: flex;
    justify-content: center;
    align-items: center;
    color: #fff0c5;
    font-size: 23px;
}

.envelope.open .flap,
.envelope.open::before {
    transform: rotateX(180deg);
}

.envelope.open .seal {
    opacity: 0;
}

.open-text {
    position: center;
    top: 75%;
    width: 100%;
    text-align: center;
    font-size: 24px;
    letter-spacing: 2px;
    color: #92703d;
}

.polaroid {
    position: absolute;
    width: 145px;
    background: white;
    padding: 9px 9px 27px;
    box-shadow: 0 7px 18px #795b3030;
    z-index: 2;
}

.polaroid img {
    display: block;
    width: 100%;
    height: 125px;
    object-fit: cover;
}

.p1 { top: 7%; left: 8%; transform: rotate(-10deg); }
.p2 { top: 9%; right: 8%; transform: rotate(9deg); }
.p3 { left: 5%; top: 53%; transform: rotate(8deg); }
.p4 { right: 5%; top: 53%; transform: rotate(-8deg); }
.p5 { bottom: 3%; left: 50%; transform: translateX(-50%) rotate(3deg); }

.letter-screen {
    display: none;
    min-height: 100vh;
    padding: 50px 20px;
    justify-content: center;
    align-items: center;
    opacity: 0;
    transition: opacity 1s ease;
}

.letter {
    max-width: 650px;
    width: 100%;
    background: #fffdf5;
    padding: 45px;
    border-radius: 5px;
    box-shadow: 0 10px 35px #92703d25;
    line-height: 1.9;
    position: relative;
    animation: rise 1s ease forwards;
}

.letter h1 {
    text-align: center;
    color: #b78636;
    font-size: 28px;
}

.letter-content {
    white-space: pre-wrap;
    min-height: 200px;
}

.signature {
    text-align: right;
    margin-top: 35px;
}

@keyframes rise {
    from {
        transform: translateY(35px);
        opacity: 0;
    }
    to {
        transform: translateY(0);
        opacity: 1;
    }
}

/* MUSIC BUTTON */
.music-toggle {
    position: fixed;
    right: 18px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 20;
    width: 52px;
    height: 52px;
    border: none;
    border-radius: 50%;
    background: #c79542;
    color: white;
    font-size: 23px;
    cursor: pointer;
    box-shadow: 0 5px 15px #8b642e40;
    transition: 0.3s;
}

.music-toggle:hover {
    transform: translateY(-50%) scale(1.08);
}

/* PLAYLIST SIDEBAR */
.music-panel {
    position: fixed;
    top: 0;
    right: -340px;
    width: 320px;
    max-width: 88vw;
    height: 100vh;
    background: #fffaf0;
    z-index: 30;
    padding: 25px 20px;
    box-shadow: -8px 0 25px #795b3020;
    transition: right 0.4s ease;
    overflow-y: auto;
}

.music-panel.active {
    right: 0;
}

.music-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    border-bottom: 1px solid #ead8ae;
    padding-bottom: 15px;
}

.music-header h2 {
    font-size: 19px;
    line-height: 1.4;
    color: #a87832;
    margin: 0;
}

.close-music {
    border: none;
    background: transparent;
    color: #987344;
    font-size: 25px;
    cursor: pointer;
}

.music-subtitle {
    font-size: 12px;
    color: #a58b66;
    margin: 17px 0;
    letter-spacing: 1px;
}

.song {
    background: #fff1d2;
    border-radius: 12px;
    padding: 13px;
    margin-bottom: 12px;
}

.song-title {
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 9px;
}

.song-controls {
    display: flex;
    align-items: center;
    gap: 9px;
}

.play-button {
    border: none;
    border-radius: 50%;
    width: 34px;
    height: 34px;
    background: #c79542;
    color: white;
    cursor: pointer;
    flex-shrink: 0;
}

.song-status {
    font-size: 11px;
    color: #9a805b;
}

audio {
    display: none;
}

.music-note {
    text-align: center;
    color: #a58b66;
    font-size: 12px;
    margin-top: 25px;
    line-height: 1.6;
}

@media (max-width: 600px) {
    .polaroid {
        width: 105px;
        padding: 6px 6px 20px;
    }

    .polaroid img {
        height: 90px;
    }

    .p1 { left: 3%; top: 10%; }
    .p2 { right: 3%; top: 10%; }
    .p3 { left: 2%; top: 58%; }
    .p4 { right: 2%; top: 58%; }
    .p5 { bottom: 4%; }

    .envelope {
        width: 250px;
        height: 165px;
    }

    .seal {
        top: 60px;
    }

    .letter {
        padding: 28px 22px;
    }

    .music-toggle {
        right: 12px;
        top: auto;
        bottom: 20px;
        transform: none;
    }

    .music-toggle:hover {
        transform: scale(1.08);
    }
}
</style>
</head>

<body>

<!-- OPENING SCREEN -->
<div class="opening" id="opening">

    <!-- POLAROID PHOTOS: REPLACE THE IMAGE LINKS -->
    <div class="polaroid p1">
        <img src="YOUR-PHOTO-LINK-1" alt="Memory 1">
    </div>

    <div class="polaroid p2">
        <img src="YOUR-PHOTO-LINK-2" alt="Memory 2">
    </div>

    <div class="polaroid p3">
        <img src="YOUR-PHOTO-LINK-3" alt="Memory 3">
    </div>

    <div class="polaroid p4">
        <img src="YOUR-PHOTO-LINK-4" alt="Memory 4">
    </div>

    <div class="polaroid p5">
        <img src="YOUR-PHOTO-LINK-5" alt="Memory 5">
    </div>

    <div>
        <div class="envelope" id="envelope" onclick="openLetter()">
            <div class="flap"></div>
            <div class="seal">♡</div>
        </div>
        <div class="open-text">CLICK TO OPEN</div>
    </div>
</div>

<!-- LETTER SCREEN -->
<div class="letter-screen" id="letterScreen">
    <div class="letter">
        <h1>To Someone Special ♡</h1>

        <div class="letter-content">
Write your letter here.

You can make it as long as you want!
        </div>

        <div class="signature">
            With love,<br>
            Your Name ♡
        </div>
    </div>
</div>

<!-- MUSIC BUTTON -->
<button class="music-toggle" onclick="toggleMusicPanel()" title="Open playlist">
    ♫
</button>

<!-- MUSIC SIDEBAR -->
<div class="music-panel" id="musicPanel">

    <div class="music-header">
        <h2>Songs That Remind Me of You</h2>
        <button class="close-music" onclick="toggleMusicPanel()">×</button>
    </div>

    <p class="music-subtitle">A LITTLE PLAYLIST YOU CAN LISTEN TO WHILE YOU READ ♡</p>

    <!-- SONG 1 -->
    <div class="song">
        <div class="song-title">Intertwine- Over October, The Ridleys</div>
        <div class="song-controls">
            <button class="play-button" onclick="playSong(0)">▶</button>
            <span class="song-status" id="status0">Press to play</span>
        </div>
        <audio id="audio0" src="C:\Users\Jaeda Saupan\Downloads\html\music\song1.mp3"></audio>
    </div>

    <div class="song">
        <div class="song-title">Oh to be loved- JVKE</div>
        <div class="song-controls">
            <button class="play-button" onclick="playSong(1)">▶</button>
            <span class="song-status" id="status1">Press to play</span>
        </div>
        <audio id="audio1" src="C:\Users\Jaeda Saupan\Downloads\html\music\song2.mp3"></audio>
    </div>

    <div class="song">
        <div class="song-title">Just the way you are- Bruno Mars</div>
        <div class="song-controls">
            <button class="play-button" onclick="playSong(2)">▶</button>
            <span class="song-status" id="status2">Press to play</span>
        </div>
        <audio id="audio2" src="C:\Users\Jaeda Saupan\Downloads\html\music\song3.mp3"></audio>
    </div>

    <div class="song">
        <div class="song-title">Tahanan- Adie</div>
        <div class="song-controls">
            <button class="play-button" onclick="playSong(3)">▶</button>
            <span class="song-status" id="status3">Press to play</span>
        </div>
        <audio id="audio3" src="C:\Users\Jaeda Saupan\Downloads\html\music\song4.mp3"></audio>
    </div>

    <p class="music-note">
        Some songs just bring back memories.<br>
        Here's a little collection of mine. ♡
    </p>
</div>

<script>
function openLetter() {
    const envelope = document.getElementById("envelope");
    const opening = document.getElementById("opening");
    const letterScreen = document.getElementById("letterScreen");

    envelope.classList.add("open");

    setTimeout(() => {
        opening.style.opacity = "0";
    }, 900);

    setTimeout(() => {
        opening.style.display = "none";
        letterScreen.style.display = "flex";

        setTimeout(() => {
            letterScreen.style.opacity = "1";
        }, 50);
    }, 1700);
}

function toggleMusicPanel() {
    document.getElementById("musicPanel").classList.toggle("active");
}

const songs = [
    document.getElementById("audio0"),
    document.getElementById("audio1"),
    document.getElementById("audio2"),
    document.getElementById("audio3")
];

let currentSong = -1;

function updateSongButtons() {
    songs.forEach((song, index) => {
        const button = document.querySelectorAll(".play-button")[index];
        const status = document.getElementById("status" + index);

        if (song.paused) {
            button.textContent = "▶";
            status.textContent = "Press to play";
        } else {
            button.textContent = "Ⅱ";
            status.textContent = "Now playing ♫";
        }
    });
}

function playSong(index) {
    const selectedSong = songs[index];

    if (selectedSong.paused) {
        songs.forEach((song, i) => {
            if (i !== index) {
                song.pause();
                song.currentTime = 0;
            }
        });

        selectedSong.play().then(() => {
            currentSong = index;
            updateSongButtons();
        }).catch(() => {
            document.getElementById("status" + index).textContent =
                "Add a valid audio link first";
        });

    } else {
        selectedSong.pause();
        updateSongButtons();
    }
}

songs.forEach((song, index) => {
    song.addEventListener("ended", () => {
        document.getElementById("status" + index).textContent = "Finished";
        updateSongButtons();
    });
});
</script>

</body>
</html>

