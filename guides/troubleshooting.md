# Troubleshooting

Common problems, each with its fix.

## My new site shows "404"

GitHub Pages and Codeberg Pages take a few minutes to put a new site online. Wait a few minutes, then reload the page.

## Docsify-This shows "Whoops!"

Docsify-This can only read a **public** repository. Check that your repository is public, and that the link's `basePath` names it and its branch, such as `main`.

## My site still shows the old pages

Browsers and web servers keep copies of pages for a few minutes. Wait a few minutes, then reload with **Shift** held down. This is more likely when you publish again under a repository name you used before.

## Replace on GitHub isn't offered

Replacing works with GitHub for now, for repositories that Site Starter published, on their `main` branch. A shared setup link always creates a new repository, so open your own setup with your update link – see [Updating a Published Site](/guides/updating.md).

## Publishing to Codeberg asks me to sign in again

Site Starter's access to your Codeberg account ends once publishing is done, within an hour, so publishing again starts with a new sign-in.

## My answers are gone

Your answers are kept in the browser you used, so a private window, another browser or clearing the site's data starts afresh. Use **Save a copy** to keep your setup, and open it on any computer.

Still stuck? [Open an issue](https://github.com/hibbitts-design/docsify-site-starter/issues) with what you chose, what you expected and what happened instead.
