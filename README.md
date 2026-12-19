# Dr. Shikha Parmar Classes — Study Material

A lightweight static website for GitHub Pages. It uses one HTML file and no frameworks, packages, build tools, or database.

## Add a new lecture

Open `index.html` and find the section marked `VIDEO ENTRIES`.

Copy one `.study-item` block and edit:

- `data-title`: the lecture title shown in the list.
- `data-keywords`: extra search terms (chapter, subject, class, topic).
- `.youtube` link: the full YouTube video URL. The video player appears only after a lecture is clicked; it is not loaded while browsing the list.
- `.document` links: add one line for each PDF, notes file, worksheet, or other resource. Set `data-name` to the label users should see.

Example:

```html
<div class="study-item" data-title="Photosynthesis" data-keywords="biology plants leaves class 10">
  <a class="youtube" href="https://www.youtube.com/watch?v=YOUR_VIDEO_ID">Watch lecture</a>
  <a class="document" href="https://example.com/notes.pdf" data-name="Chapter Notes (PDF)"></a>
  <a class="document" href="https://example.com/questions.pdf" data-name="Practice Questions (PDF)"></a>
</div>
```

For documents, use publicly accessible links. Google Drive links must have sharing set so viewers with the link can access them.

## Pagination

The default is 10 lectures per page. To change it, edit:

```js
const VIDEOS_PER_PAGE = 10;
```

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `study-material`).
2. Upload `index.html` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide the published website URL.

Whenever you add or update a lecture, commit the edited `index.html` file. GitHub Pages will publish the update automatically.
