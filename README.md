# ARA — Fashion Design & Photography

A lightweight, responsive static website for ARA.

## Run locally
Open `index.html` in a browser, or serve the repository with any static host (Vercel, GitHub Pages, Netlify).

## Performance approach
- No framework, bundler, runtime dependency, or JavaScript library.
- Hero poster renders first; the video source is attached only when the hero enters view.
- Video is skipped when Save-Data is enabled, the connection reports 2G, or reduced motion is requested.
- Gallery images are lazy-loaded and decoded asynchronously.
- Video pauses when the page is hidden.
- The site remains usable if the video never loads.

## Before launch
1. Replace the sample Unsplash gallery images with ARA's own approved photographs.
2. Replace the hero video with a short, compressed ARA-owned/licensed MP4. Keep it muted, silent, and ideally under 2–3 MB.
3. Add a matching compressed WebP/AVIF poster in the hero CSS and video poster attribute.
4. Test on a real slow mobile connection and verify the poster is visible when video is disabled.

## Contact
- +234 815 245 4481
- +234 802 277 5827

The current hero video is a sample Pexels runway clip. Replace it with ARA's own footage before commercial launch.
