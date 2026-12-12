name: Snake

on:
  schedule:
    - cron: "0 0 * * *"   # atualiza todo dia
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: ianmodding
          outputs: |
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=#B8F900&color_dots=#161616,#2A3800,#4F6B00,#7FA600,#B8F900

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
