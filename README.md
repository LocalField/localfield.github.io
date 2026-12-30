# localfield.github.io

The source of <https://localfield.github.io>. GitHub builds the site from this repository.

- **A post** is a Markdown file `_posts/YYYY-MM-DD-title.md`. It starts with

  ```yaml
  ---
  layout: post
  title: The title as it should appear
  ---
  ```

  and the text follows. The front page lists posts by date.
- **A repository** on the front page is an entry in `_data/repos.yml`.
- **The line under the title** is `intro` in `_config.yml`.

The license is Apache-2.0.
