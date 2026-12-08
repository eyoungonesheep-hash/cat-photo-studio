# Cat Photo Studio — Little Paws Studio

A responsive, multi-page website created for **CCT360 Project 2 (Web Development II)**. Little Paws Studio is a **fictional cat photography studio**, used to explore front-end layout, visual presentation and Bootstrap components.

The studio services, photographer profile, work history, education description, journal dates and self-rated skill percentages are course website content. They are **not evidence of a real photography business or the author’s academic/professional record**. The author’s graduate-application CV is a separate document.

## Features

- Five connected pages: Home, Gallery, Cat Blog, Resume and Contact.
- Responsive Bootstrap 5.3.3 grid and navigation, including a mobile menu and portfolio dropdown.
- Image carousel, portrait cards and expandable blog entries.
- Locally included photography and an HTML video player.
- Contact form with required-field validation and an explicit demo confirmation.
- Custom CSS for a soft, pet-photography visual style.

## Technology

HTML5, CSS3, JavaScript and Bootstrap 5.3.3. Bootstrap CSS and its bundled JavaScript load from jsDelivr; an internet connection is required for those dependencies. No package manager or build step is required.

## Run

Open `index.html` in a modern browser, keeping all folders beside it. For a local HTTP server, run the following from this folder:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

- `index.html`: home page, introduction, cards and video.
- `gallery.html`: featured carousel and photo grid.
- `journal.html`: expandable photography journal.
- `resume.html`: fictional photographer profile used as a layout exercise.
- `contact.html`: form validation demo; no email, booking or backend service.
- `css/style.css`: custom visual styling and breakpoints.
- `media/image/`: local images.
- `media/video/1.mp4`: local video.
- `documentation.pdf`: supplied course project documentation.

## Hosting

Upload the **unzipped contents** to a repository such as `cat-photo-studio`. Keep `index.html` at the repository root. For GitHub Pages, choose Settings → Pages → Deploy from a branch → main → /(root).

## Portfolio preparation

Image filename extensions were normalised to match their HTML references on case-sensitive hosting. The contact form now always prevents network submission and shows a demo message. Coursework labels distinguish the fictional studio/profile from real employment. Original project content and media have otherwise been retained.

No licence has been assigned on the author’s behalf. Included media are retained from the supplied coursework archive.
