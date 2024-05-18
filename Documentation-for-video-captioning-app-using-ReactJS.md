 # Installation and tailwind configuration



# step 1: 
        npm create vite@latest 
  # step 2:
###  (a) select React 
###           (b) select javascript
###           (c) rename project name 
###           (d) Navigate into the Project Directory
               cd project-name
###  (e)       Install Dependencies: Install the required dependencies:
          npm install
# Step 3:  (a) Install and Configure Tailwind CSS 
          npm install -D tailwindcss postcss autoprefixer
          npx tailwindcss init -p 
###        (b) Open tailwind.config.js and set the content
 ```javascript
/** @type {import('tailwindcss').Config} /
module.exports = {
content: [
"./index.html",
"./src/**/.{js,ts,jsx,tsx}",
],
theme: {
extend: {},
},
plugins: [],
}
```

### (f) Add Tailwind Directives to Your CSS
###     Create a CSS file (e.g., src/index.css)
 ###  /* src/index.css */

```css
  // index.css
@tailwind base;
@tailwind components;
@tailwind utilities;
```


# Technical decisions and user experience considerations with code snippets:
##  1 ) State Management with useState:
 ### Used useState for managing component state
```javascript 
 // App.jsx

import { useState } from "react";

const [videoUrl, setVideoUrl] = useState("");
const [captionText, setCaptionText] = useState("");
const [captionTime, setCaptionTime] = useState("");
const [captions, setCaptions] = useState([]);
const [videoSource, setVideoSource] = useState("");
const [currentCaption, setCurrentCaption] = useState("");
```


#  2 )Ref for Video Element:

### Utilized useRef to create a reference to the video element.
 
```javascript 
import { useRef } from "react";
const videoRef = useRef(null);
```

#  3) Adding Captions:

### Implemented logic to add captions when the user clicks "Add Caption"
 
```javascript 
      // App.jsx
     
  const handleAddCaption = () => {
    if (videoUrl && captionText && captionTime) {
      if (!videoSource) {
        setVideoSource(videoUrl);
      }
      setCaptions([
        ...captions,
        { time: parseFloat(captionTime), text: captionText },
      ]);
      setCaptionText("");
      setCaptionTime("");
    } else {
      alert("Please enter a valid video URL, caption text, and timestamp.");
    }
  };
```


#  4 ) UseEffect for Captions:

### Used useEffect for adding event listener to update current caption.
 ```javascript 
       // App.jsx

 useEffect(() => {
    const videoElement = videoRef.current;
    const handleTimeUpdate = () => {
      const currentTime = videoElement.currentTime;
      const currentCaption = captions.find(
        (caption) => Math.abs(caption.time - currentTime) < 0.5
      );
      setCurrentCaption(currentCaption ? currentCaption.text : "");
    };

    if (videoElement) {
      videoElement.addEventListener("timeupdate", handleTimeUpdate);
      return () => {
        videoElement.removeEventListener("timeupdate", handleTimeUpdate);
      };
    }
  }, [captions]);
```

# 5) User Interface:

### Designed UI using Tailwind CSS for responsiveness.
 
```css
     // App.jsx

 <div className="flex flex-col lg:flex-row lg:space-x-6 space-y-6 lg:space-y-0">
          <div className="flex-1">
            <div className="space-y-4">
              <div>
                <label
                  htmlFor="videoUrl"
                  className="block text-sm font-medium text-gray-700"
                >
                  Video URL:
                </label>
                <input
                  type="text"
                  id="videoUrl"
                  value={videoUrl}
                  onChange={(e) => setVideoUrl(e.target.value)}
                  placeholder="Enter video URL here"
                  className="mt-1 block w-full p-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring focus:ring-emerald-300"
                />
              </div>
              <div>
                <label
                  htmlFor="captionText"
                  className="block text-sm font-medium text-gray-700"
                >
                  Caption Text:
                </label>
                <input
                  type="text"
                  id="captionText"
                  value={captionText}
                  onChange={(e) => setCaptionText(e.target.value)}
                  placeholder="Enter caption text here"
                  className="mt-1 block w-full p-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring focus:ring-emerald-300"
                />
              </div>
              <div>
                <label
                  htmlFor="captionTime"
                  className="block text-sm font-medium text-gray-700"
                >
                  Timestamp (in seconds):
                </label>
                <input
                  type="number"
                  id="captionTime"
                  value={captionTime}
                  onChange={(e) => setCaptionTime(e.target.value)}
                  placeholder="Enter time in seconds"
                  className="mt-1 block w-full p-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring focus:ring-emerald-300"
                />
              </div>
              <button
                onClick={handleAddCaption}
                className="w-full bg-emerald-500 text-white py-2 rounded-md hover:bg-emerald-600"
              >
                Add Caption
              </button>
            </div>
          </div>
          <div className="flex-1 relative">
            <video
              ref={videoRef}
              id="videoPlayer"
              controls
              className="w-full mt-6 h-4/5   rounded-lg shadow-md"
            >
              {videoSource && <source src={videoSource} type="video/mp4" />}
              Your browser does not support the video tag.
            </video>
            {currentCaption && (
              <div className=" bottom-1/4 absolute left-1/2 transform -translate-x-1/2 text-lg bg-black text-white  px-4  shadow-lg">
                {currentCaption}
              </div>
            )}
          </div>
        </div>
```


# 6) Accessibility:

### Ensured proper labeling and contrast for accessibility
 
```css
    // App.jsx

 <label htmlFor="videoUrl" className="block text-sm font-medium text-gray-700">
  Video URL:
</label>
```



#  7 ) Imports:
 
```javascript
    // main.jsx

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";
```

#  8) Rendering with Concurrent Mode and StrictMode:
  ```javascript 
     main.jsx
   
ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```



#   Note    : I  would build next given more time to optimize for user experience
###   1)   Integrate with translation services to offer automatic translation of captions into multiple languages, 
###   2)    options to personalize their captioning experience, such as choosing different caption styles, fonts, and colors, and adjusting the position and size of captions on the video player.





 


 
