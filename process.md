## Process for Newsletter Generation

1. Search for news.
2. Extract content.
3. Generate HTML.

### Search for news.

- The file `sources.md` contains a list of pages where relevant news can be searched.
- The file `santas-guideline.md` contains the guidelines to determine the relevance of the news.
- You must select 4 relevant news items.

### Extract content.

- Once the relevant news items are identified, the following should be extracted:
    - News title.
    - News summary.
    - Link to the original news.
    - Featured image of the news.

### Generate HTML.

- The file `News Template.html` contains the template to be used to generate the newsletter HTML.
- Only modify `<!-- News Section -->` in the template. The rest must remain intact.
- Use the following format to add the new news section.
```HTML
<div class="noticia">
            <h2>
                <a href="{NEWS URL}" target="_blank" style="color:#24292f;text-decoration:none;">
                    {NEWS TITLE}
                </a>
            </h2>
            <img src="{FEATURED IMAGE}" alt="Featured image of the news" width="700">
            <p>{NEWS SUMMARY}</p>
            <p><a href="{NEWS URL}" target="_blank">Read more</a></p>
        </div>
```
- If the news is a YouTube video and does not have a cover image, use the YouTube thumbnail as the representative image. The thumbnail URL has the following format:
```
https://img.youtube.com/vi/{VIDEO ID}/hqdefault.jpg
```
- Create a file named `News <MMM> <YYYY> <week_number>.html`.
- Save the file in the corresponding folder within the `page` folder. For example:
    - `page/2026/dec/News <MMM> <YYYY> <week_number>.html`

- Validate that the file contains the 4 added news items.

### Update newsletter-editions.md.

- Propose the generated HTML file and the edition index together in a pull request targeting `main`.
- Add a relative link to the new edition under `Published Editions` in `newsletter-editions.md`.