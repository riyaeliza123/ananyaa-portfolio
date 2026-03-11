# Ananyaa Portfolio (Fly.io Ready)

Simple portfolio website with two profiles in tabs:
- Research Profile
- Consultant Profile

## Local preview
Open `index.html` in a browser.

## Deploy to Fly.io
1. Install Fly CLI: https://fly.io/docs/hands-on/install-flyctl/
2. Login:
   ```bash
   fly auth login
   ```
3. Update app name in `fly.toml` (`app = "ananyaa-portfolio"`) to a globally unique name.
4. Deploy:
   ```bash
   fly launch --no-deploy
   fly deploy
   ```

## Add your photos/graphics
- Hero placeholder is in `index.html` under `.hero__image-placeholder`.
- Replace it with `<img>` tags when ready.
