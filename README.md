# Changhao He - academic homepage

Source of <https://a3276766919shushu.github.io/HEC/>, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (MIT license, see `LICENSE`).

## Publish (one time)

1. Push this folder to the `main` branch of `a3276766919shushu/HEC` (done).
2. In the repository, open **Settings > Actions > General > Workflow permissions** and select **Read and write permissions**.
3. Open the **Actions** tab, enable workflows if asked, and wait for the **Deploy site** run to finish. It creates a `gh-pages` branch.
4. Open **Settings > Pages** and set the branch to `gh-pages`.

## Update

| To change            | Edit                                                                             |
| -------------------- | -------------------------------------------------------------------------------- |
| Bio, address, photo  | `_pages/about.md` (photo file goes in `assets/img/`, name it in `profile_image`) |
| Publications         | `_bibliography/papers.bib`                                                       |
| News                 | add a file to `_news/` named `YYYY-MM-DD-title.md`                               |
| Code repositories    | `_data/repositories.yml`                                                         |
| Email, social icons  | `_data/socials.yml`                                                              |
| Name, URL, site text | `_config.yml`                                                                    |
| Colors, home layout  | `assets/css/main.scss` (bottom section)                                          |

Useful BibTeX fields in `papers.bib`: `arxiv` (identifier only), `doi`, `code` (repository URL), `pdf` (file in `assets/pdf/` or a URL), `slides`, `poster`, `selected = {true}` (shows the paper on the home page).

Every push to `main` rebuilds and redeploys the site.
