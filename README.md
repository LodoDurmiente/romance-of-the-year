# Romance of the Year

**A personal celebration of romance in anime and manga.**

[Visit the live site](https://theromanceawards.pages.dev/)

Romance of the Year is a small, independently curated awards site for the
romance anime and manga I watch and read. Each edition brings together
standout series, characters, couples, music, and discoveries in a browsable
year-by-year showcase.

The awards reflect one person's taste and viewing or reading experience. They
are meant to celebrate the medium, not to be an objective ranking or an
industry award.

## What the site includes

- A landing page that links to every available annual edition.
- A dedicated page for each edition, with nominees grouped by category.
- Winner highlighting that can be toggled on or off.
- YouTube embeds for opening and ending nominees.
- An about page with the award approach and explanations for each category.
- A responsive, dark gala-inspired interface.

## How nominations and winners are chosen

### Nominees

Nominees are selected from the romance works I have personally watched or
read. I shortlist four entries for each category, choosing the ones I feel
best fit its focus. The selection is necessarily limited to the works I have
experienced, so deserving titles may not appear.

### Winners

I compare the strengths and weaknesses of each nominee in its category, then
rule out the entries I feel are less deserving of that particular award. The
remaining choice is my winner. This is a subjective process rather than a
formal scoring system, and the result should be understood as a personal
opinion.

## Award categories

Each edition may include a different selection of categories. The current
edition covers:

| Category                      | What it recognizes                                                                                   |
| ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| Anime of the Year             | The romance anime with the strongest overall story, characters, and development.                     |
| Manga of the Year             | The romance manga with the strongest overall narrative, characters, and development.                 |
| Best Couple / Chemistry       | A memorable relationship, recognized for its development, natural interactions, or romantic tension. |
| Best-Developed Character      | A character whose growth and development stand out.                                                  |
| Best Continuation             | A sequel or follow-up that builds especially well on an existing story.                              |
| Most Innovative / Original    | A romance anime with a particularly original idea or premise.                                        |
| Best Animation / Visual Style | An anime that stands out for its animation, art direction, or visual identity.                       |
| Best Manga Art                | A manga distinguished by its artwork, including its linework and panel composition.                  |
| Best Opening                  | An anime opening that stands out both musically and visually.                                        |
| Best Ending                   | An anime ending that leaves the strongest impression.                                                |
| Biggest Discovery             | A work from any year that became a particularly enjoyable discovery this year.                       |
| Most Anticipated Anime        | The upcoming anime release generating the most excitement for the following year.                    |

Category descriptions are stored with each edition's data and shown on the
about page.

## Run locally

### Requirements

- Node.js `>=22.23.4` (required by the installed Astro version)
- [pnpm](https://pnpm.io/)

### Setup

```sh
git clone https://github.com/LodoDurmiente/romance-of-the-year.git
cd romance-of-the-year
pnpm install
pnpm dev
```

Open the local URL printed by Astro, usually `http://localhost:4321`.

### Available commands

| Command                | Description                               |
| ---------------------- | ----------------------------------------- |
| `pnpm dev`             | Start the local Astro development server. |
| `pnpm build`           | Build the static site into `dist/`.       |
| `pnpm preview`         | Preview the production build locally.     |
| `pnpm astro -- --help` | Show Astro CLI help.                      |

## Deployment

The project builds as a static site. Run `pnpm build` and publish the generated
`dist/` directory to a static hosting provider. No application server is
required to serve the built pages.

## Add an annual edition

Editions are JSON files in `src/data/`. The home page discovers these files
automatically, and Astro generates a page at `/<year>` for each one.

1. Copy an existing edition, such as `src/data/2026.json`, to
   `src/data/<year>.json`.
2. Set the edition's `year`, `title`, and `coverImage`.
3. Add its categories and nominees. Keep each category's `id` stable across
   editions when it represents the same award; the about page uses these IDs
   to group category descriptions.
4. Provide a `description` for each category so it can be explained on the
   about page.
5. Add each nominee's `title`, `image`, and `isWinner` value. `subtitle` and
   `mediaUrl` are optional; `mediaUrl` supports YouTube links for embedded
   opening or ending videos.
6. Run `pnpm build` to confirm that the edition generates successfully.

Example:

```json
{
  "year": 2027,
  "title": "Romance Anime & Manga Awards 2027",
  "coverImage": "https://example.com/cover.jpg",
  "categories": [
    {
      "id": "anime-del-ano",
      "name": "Anime del Año",
      "description": "The romance anime with the strongest overall story and characters.",
      "nominees": [
        {
          "title": "Example Title",
          "subtitle": "Studio or additional detail",
          "image": "https://example.com/nominee.jpg",
          "isWinner": true
        }
      ]
    }
  ]
}
```

## Project structure

```text
.
├── public/                 # Favicon and other static assets
├── src/
│   ├── components/         # Shared Astro UI components
│   ├── data/               # One JSON file per awards edition
│   ├── layouts/            # Shared page layout
│   ├── pages/              # Home, about, 404 and generated year pages
│   └── styles/             # Global Tailwind CSS and theme
├── astro.config.mjs
└── package.json
```

## Built with

- [Astro](https://astro.build/) for static site generation.
- [Tailwind CSS](https://tailwindcss.com/) for styling, integrated through
  Vite.
- TypeScript for typed page data.

## Contributing and feedback

This is a personal project, but thoughtful suggestions and corrections are welcome.
Use [GitHub Issues](https://github.com/LodoDurmiente/romance-of-the-year/issues)
for feedback, corrections, or to discuss larger changes before starting work.
Pull requests should include a clear summary and pass `pnpm build`.

## Credits and rights

This is a personal, non-commercial project. Artwork, images, music, and videos
remain the property of their respective creators, publishers, studios, and
rights holders. Media is included for identification and presentation of the
nominees; the project does not claim ownership of it.

## License

No license is currently specified for this repository. Unless a license is
added, no permission is granted to reuse or redistribute its code.
