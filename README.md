HITESH & MANISHA — WEDDING INVITATION WEBSITE

FILES
- index.html                 The complete single-page website.
- assets/story/story-01.jpg through story-06.jpg   Replace with your couple photos.
- assets/music/wedding.mp3   Replace with your wedding background music.

PHOTO UPLOAD
1. Prepare portrait photos (Instagram 4:5 or 9:16 is fine).
2. Rename them story-01.jpg, story-02.jpg, ... story-06.jpg.
3. Upload them into the GitHub repository folder assets/story/.
4. The website uses object-fit: contain, so the entire photo remains visible and is not cropped.
5. To add more than six photos, duplicate a story-card block in index.html and update its image filename, alt text, and caption.

MUSIC UPLOAD
1. Rename your audio file to wedding.mp3.
2. Upload it to assets/music/wedding.mp3.
3. Music is started only after a visitor taps the floating music button; mobile browsers generally block autoplay.

GITHUB + VERCEL DEPLOYMENT
1. Create a new GitHub repository (for example: hitesh-manisha-wedding).
2. Upload index.html to the repository root. Upload the assets/ folder with the photos and music.
3. Open Vercel and choose Add New -> Project.
4. Import your GitHub repository.
5. Framework Preset: Other. Build Command: leave blank. Output Directory: leave blank or set to . if Vercel requires a value. Install Command: leave blank.
6. Click Deploy. Vercel will publish the site and give you a shareable .vercel.app URL.
7. Whenever you add or replace photos/music in GitHub, Vercel will redeploy automatically if the repository is connected.

IMPORTANT DETAILS TO VERIFY BEFORE SHARING
- Function cards retain the address exactly as provided: 2/413 C, Housing Board Colony, Nagaur.
- The How to Reach card retains the separately provided address: 2/413 S, Housing Board Colony, Nagaur.
- The supplied Google Maps short link resolves to coordinates 27.181068, 73.742369; the directions button navigates to that pin.
- The ceremony and pheras are shown as taking place at night in Didiya Kalan.
- Blessings and RSVP forms open WhatsApp to Hitesh (+91 80004 35558) with a prefilled message. The visitor must press Send in WhatsApp. The site does not store form submissions on a server.
