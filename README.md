name: Generate contribution snake 🐍

on:
  # Rebuild every 12 hours
  schedule:
    - cron: "0 */12 * * *"
  # Allow manual runs from the Actions tab
  workflow_dispatch:
  # Rebuild when you push to main
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Generate snake animation
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Push to the output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8957e5,100:2ea043&height=190&section=header&text=thefirsttime11&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=every%20expert%20was%20once%20a%20beginner&descAlignY=60&descSize=18" alt="thefirsttime11" />

<br />

[snake.yml](https://github.com/user-attachments/files/35556958/snake.yml)
<img src="https://img.shields.io/github/followers/thefirsttime11?label=Followers&style=for-the-badge&logo=github&color=8957e5" alt="Followers" />
<img src="https://komarev.com/ghpvc/?username=thefirsttime11&label=Visitors&style=for-the-badge&color=2ea043" alt="Visitors" />

</div>

---

## 👋 Hello, world

```python
class TheFirstTime11:
    def __init__(self):
        self.github = "thefirsttime11"
        self.mindset = "Everything starts with a first time"
        self.currently = ["learning", "experimenting", "building in public"]

    def say_hi(self):
        return "Glad you stopped by. Welcome to my corner of GitHub. 🌱"

print(TheFirstTime11().say_hi())
```

---

## 🌱 What this profile is about

My name says it all: **everything great begins with a first time.** The first line of code, the first bug, the first merged pull request. This is where I collect those moments.

- 🔭 Working on my first projects, and they'll show up here soon
- 📚 Learning something new every week
- 🤝 Open to collaborating, asking questions, and sharing what I learn
- 🎯 Goal: ship small things, often, and get a little better each time

---

## 🛠️ Toolbox

*Growing with every project*

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

---

## 📊 My GitHub journey

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=thefirsttime11&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=thefirsttime11&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=thefirsttime11&theme=tokyonight&hide_border=true" alt="Streak stats" />

</div>

---

## 🐍 The snake is hungry

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thefirsttime11/thefirsttime11/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/thefirsttime11/thefirsttime11/output/github-snake.svg" />
  <img alt="Contribution snake eating my commits" src="https://raw.githubusercontent.com/thefirsttime11/thefirsttime11/output/github-snake.svg" />
</picture>

*Every commit you make feeds the snake. Keep it fed.*

</div>

---

## 🗺️ Roadmap of firsts

- [x] Create my GitHub profile
- [ ] Publish my first repository
- [ ] Make my first contribution to open source
- [ ] Build something I'm proud of
- [ ] Help someone else with their first time

---

## 💬 Let's connect

Found a bug, have an idea, or just want to say hi? Open an issue or start a discussion on any of my repos.

<div align="center">

<br />

*"The secret of getting ahead is getting started."*

**Thanks for visiting. ⭐ Feel free to follow along!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2ea043,100:8957e5&height=100&section=footer" alt="footer" />

</div>
