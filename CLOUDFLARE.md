# Cloudflare Pages

Connect this GitHub repository to a Pages project.

- Production branch: `main`
- Production deployments: disable if preview-only hosting is desired
- Preview branch control: custom branches, include `develop`
- Framework preset: None
- Build command: `sh build.sh`
- Build output directory: `dist`
- Root directory: repository root

The stable branch preview alias is `https://develop.<project-name>.pages.dev` after a successful deployment. Leave preview access protection disabled if public access is desired. The project must be connected in Cloudflare before deployments can run.
