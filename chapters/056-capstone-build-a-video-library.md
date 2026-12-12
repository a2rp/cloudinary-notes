# Chapter 056 - Capstone: Build a Video Library

This capstone builds a small React video library with a selectable list, a responsive player, accessible titles, and captions. It uses adaptive HLS playback for longer videos. For a short clip, progressive delivery may be simpler; choose the delivery mode that suits the content.

## 1. Plan the library

Each video record needs:

- A stable application ID.
- Cloudinary public ID.
- Title and description.
- Poster image ID or URL.
- Caption file when speech or meaningful sounds need captions.
- Playback type such as `hls` or progressive.

Keep private videos behind an application authorization flow. This capstone assumes the videos are public learning clips.

## 2. Install the video player

```bash
npm install cloudinary-video-player
```

Import its CSS and the adaptive streaming module:

```js
import cloudinary from "cloudinary-video-player";
import "cloudinary-video-player/player.min.css";
import "cloudinary-video-player/adaptive-streaming";
```

For DASH, add the module required by the installed package version. This project uses HLS only.

## 3. Create sample video records

Create `src/videoData.js`:

```js
export const videos = [
  {
    id: "upload-basics",
    publicId: "lessons/upload-basics",
    title: "Upload basics",
    description: "Learn how an upload moves from a browser to a media library.",
    posterId: "lessons/posters/upload-basics",
    captions: "captions/upload-basics-en.vtt"
  },
  {
    id: "responsive-images",
    publicId: "lessons/responsive-images",
    title: "Responsive image delivery",
    description: "See how image sizes adapt to the page layout.",
    posterId: "lessons/posters/responsive-images",
    captions: "captions/responsive-images-en.vtt"
  }
];
```

Use IDs and caption paths that exist in your own project. Keep captions synchronized when replacing a video.

## 4. Build a player component

Create `src/VideoLibrary.jsx`:

```jsx
import { useEffect, useRef, useState } from "react";
import cloudinary from "cloudinary-video-player";
import "cloudinary-video-player/player.min.css";
import "cloudinary-video-player/adaptive-streaming";
import { videos } from "./videoData";
import "./video-library.css";

export function VideoLibrary() {
  const [selectedId, setSelectedId] = useState(videos[0]?.id ?? null);
  const videoElementRef = useRef(null);
  const playerRef = useRef(null);

  const selectedVideo = videos.find((video) => video.id === selectedId);

  useEffect(() => {
    let cancelled = false;

    async function initializePlayer() {
      if (!videoElementRef.current) return;

      const player = await cloudinary.player(videoElementRef.current, {
        cloudName: "demo",
        controls: true,
        sourceTypes: ["hls"],
        aspectRatio: "16:9"
      });

      if (cancelled) {
        player.dispose();
        return;
      }

      playerRef.current = player;
      const firstVideo = videos.find((video) => video.id === selectedId);
      if (firstVideo) player.source(firstVideo.publicId);
    }

    initializePlayer().catch((error) => {
      console.error("Could not initialize the video player", error);
    });

    return () => {
      cancelled = true;
      playerRef.current?.dispose();
      playerRef.current = null;
    };
  }, []);

  useEffect(() => {
    if (selectedVideo && playerRef.current) {
      playerRef.current.source(selectedVideo.publicId);
    }
  }, [selectedVideo?.publicId]);

  if (!selectedVideo) {
    return <p>No videos are available yet.</p>;
  }

  return (
    <main className="video-library">
      <header className="video-library__header">
        <p className="eyebrow">Cloudinary learning project</p>
        <h1>Video library</h1>
        <p>Choose a lesson to begin playback.</p>
      </header>

      <div className="video-library__layout">
        <section className="video-library__main" aria-labelledby="selected-title">
          <video
            ref={videoElementRef}
            id="cloudinary-lesson-player"
            className="cld-video-player"
            controls
            playsInline
            preload="metadata"
            aria-label={selectedVideo.title}
          >
            {selectedVideo.captions && (
              <track
                key={selectedVideo.id}
                kind="captions"
                src={selectedVideo.captions}
                srcLang="en"
                label="English"
                default
              />
            )}
          </video>
          <h2 id="selected-title">{selectedVideo.title}</h2>
          <p>{selectedVideo.description}</p>
        </section>

        <nav className="video-list" aria-label="Available lessons">
          <h2>Lessons</h2>
          {videos.map((video) => (
            <button
              className="video-list__item"
              key={video.id}
              type="button"
              aria-current={video.id === selectedId ? "true" : undefined}
              onClick={() => setSelectedId(video.id)}
            >
              <span>{video.title}</span>
              <small>{video.description}</small>
            </button>
          ))}
        </nav>
      </div>
    </main>
  );
}
```

The player is created once. Selecting another lesson changes its source instead of creating another player. The effect cleanup disposes the player when the component is removed.

## 5. Add captions to the player source

The player is initialized from a standard HTML video element that contains a `<track>` child. A caption record should include language, label, and source file. Verify that the caption menu appears and that the cue timing matches the video in the installed player version.

Example WebVTT content:

```text
WEBVTT

00:00:01.000 --> 00:00:03.000
Welcome to the upload basics lesson.
```

For a real library, include actual synchronized caption files and a transcript where appropriate. The example data's `captions` value is connected to the selected video's `<track>` child. Use a valid application path for each WebVTT file.

## 6. Style the library responsively

Create `src/video-library.css`:

```css
.video-library {
  width: min(1200px, calc(100% - 32px));
  margin: 0 auto;
  padding: 40px 0 64px;
  color: #172235;
  font-family: system-ui, sans-serif;
}

.video-library__header {
  margin-bottom: 28px;
}

.video-library__header h1 {
  margin: 6px 0;
  font-size: clamp(2rem, 5vw, 3.2rem);
}

.eyebrow {
  color: #315fbd;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.video-library__layout {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(260px, 1fr);
  gap: 24px;
  align-items: start;
}

.video-library__main video {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #101722;
}

.video-list {
  display: grid;
  gap: 10px;
}

.video-list__item {
  display: grid;
  gap: 6px;
  padding: 14px;
  border: 1px solid #d6deea;
  border-radius: 12px;
  color: inherit;
  background: #fff;
  text-align: left;
  cursor: pointer;
}

.video-list__item[aria-current="true"] {
  border-color: #315fbd;
  box-shadow: 0 0 0 2px rgb(49 95 189 / 18%);
}

.video-list__item small {
  color: #566479;
  line-height: 1.4;
}

.video-list__item:focus-visible {
  outline: 3px solid #315fbd;
  outline-offset: 2px;
}

@media (max-width: 760px) {
  .video-library__layout {
    grid-template-columns: 1fr;
  }
}
```

## 7. Handle loading and playback errors

The player can emit events such as `error`, `waiting`, `playing`, and `ended`. Use these events to show a loading or error message. Do not autoplay the selected video with sound. Let the viewer choose when to begin playback.

```js
player.on("error", () => {
  setPlayerError("This lesson could not be played. Try again shortly.");
});
```

The event handler should be registered after the player is ready and removed or disposed with the player. Do not expose internal account secrets in error messages.

## 8. Verify the library

Test:

1. The first lesson loads and plays.
2. Selecting another lesson changes the source.
3. The player is disposed when the page unmounts.
4. HLS playback works in supported browsers and devices.
5. Caption controls work for videos with caption files.
6. The list can be operated with a keyboard.
7. The layout changes to one column on small screens.
8. Missing assets show a helpful error.

## Exercises with answers

### Exercise 1: Why keep a stable lesson ID?

**Answer:** It supports React list keys, selection state, analytics, and later database references even if the title changes.

### Exercise 2: Why dispose the player?

**Answer:** It releases player resources and removes its internal media element when the React component is unmounted.

### Exercise 3: Does adding a caption filename automatically enable captions?

**Answer:** No. The filename must be connected to the player's text-track configuration, and the track must be tested.

### Exercise 4: When is HLS useful?

**Answer:** For longer videos or changing network conditions where adaptive bitrate playback helps. Short clips may be better with progressive delivery.

## Coding challenge: add a lesson count and empty state

Display the number of lessons and show a clear message if the list is empty.

### Solution

```jsx
function LessonList({ items, selectedId, onSelect }) {
  if (items.length === 0) {
    return <p>No lessons are available yet.</p>;
  }

  return (
    <nav aria-label={`Available lessons, ${items.length} total`}>
      <h2>Lessons ({items.length})</h2>
      {items.map((item) => (
        <button
          key={item.id}
          type="button"
          aria-current={item.id === selectedId ? "true" : undefined}
          onClick={() => onSelect(item.id)}
        >
          {item.title}
        </button>
      ))}
    </nav>
  );
}
```

Keep the selected lesson's title visible beside the player so the user can confirm which recording is active.

## Chapter recap

- A video library needs stable records, accessible titles, posters, and captions.
- Initialize the player once, change its source when selection changes, and dispose it on unmount.
- Use HLS or DASH for suitable long-form playback, and progressive delivery for simple short clips.
- Add responsive layout, keyboard controls, and clear error states.
- Connect caption files to the player and verify playback instead of assuming they are active.

## References

- [Cloudinary video transformations](https://cloudinary.com/documentation/video_transformation)
