# easySHOP

A static site powered by Jekyll and deployed automatically to GitHub Pages.

### Features
- **Jekyll** site with a minimal production-ready scaffold
- **GitHub Pages** continuous deployment via Actions
- **PR builds** for validation before merging to `main`

### Getting Started (Local Development)
You can run the site locally in two ways.

- **With Ruby and Bundler** (recommended for contributors)
  1. Install Ruby (3.x) and Bundler
  2. Install dependencies:
     ```bash
     gem install bundler
     bundle install
     ```
  3. Serve locally:
     ```bash
     bundle exec jekyll serve --livereload
     ```
  4. Open `http://localhost:4000` in your browser.

- **With Docker** (no local Ruby required)
  ```bash
  docker run --rm \
    -v "$PWD":/srv/jekyll \
    -p 4000:4000 \
    jekyll/jekyll:4 \
    jekyll serve --livereload --watch
  ```

### Project Structure
- `_config.yml`: Jekyll configuration
- `index.md`: Home page
- `.github/workflows/jekyll-gh-pages.yml`: CI/CD pipeline for GitHub Pages
- `.gitignore`: Ignores build artifacts and caches

### Deployment
- Every push to `main` builds and deploys the site to GitHub Pages
- Pull requests build the site for validation (no deploy)
- Configure the Pages settings in your repository to use the `GitHub Actions` workflow as the source

### Contributing
- Create a feature branch
- Commit with clear messages
- Open a pull request; ensure CI checks pass

### License
This project is licensed under the MIT License. See `LICENSE` for details.