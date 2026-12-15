<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Julian%20Patterson&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Cloud%20Software%20Engineer%20%40%20Thomson%20Reuters&descAlignY=58&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=4FC3F7&center=true&vCenter=true&width=600&lines=Hey+there!+I'm+Julian+%F0%9F%91%8B;Cloud+Software+Engineer+%40+Thomson+Reuters;AWS+%E2%80%A2+CI%2FCD+%E2%80%A2+Platform+Engineering;Python+all+day+%F0%9F%90%8D;Based+in+Minneapolis%E2%80%93St.+Paul+%F0%9F%8C%86" alt="Typing SVG" /></a>

<p>
  <img src="https://img.shields.io/badge/Thomson%20Reuters-FF8000?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Minneapolis%E2%80%93St.%20Paul-1f2937?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <a href="https://www.linkedin.com/in/julianpat"><img src="https://img.shields.io/badge/in-LinkedIn-0A66C2?style=for-the-badge" /></a>
  <img src="https://komarev.com/ghpvc/?username=julianp15&style=for-the-badge&color=0e75b6&label=Profile+Views" />
</p>

</div>

---

### 🧑‍💻 About me

```python
class Julian:
    role     = "Cloud Software Engineer"
    company  = "Thomson Reuters"
    location = "Minneapolis–St. Paul, MN"
    school   = "Carleton University"
    focus    = ["AWS", "CI/CD", "Platform Engineering", "Infrastructure as Code"]
    tools    = ["Lambda", "CloudFormation", "GitHub", "Artifactory", "Datadog"]
    stack    = ["Python", "JavaScript", "Java", "HTML/CSS"]
    certs    = ["AWS Certified Cloud Practitioner"]

    def say_hi(self):
        return "Thanks for stopping by — let's build something!"
```

### 🛠️ Tech stack

<div align="center">

**☁️ Cloud & Platform**

<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" />
<img src="https://img.shields.io/badge/AWS%20Lambda-FF9900?style=for-the-badge" />
<img src="https://img.shields.io/badge/CloudFormation-FF4F8B?style=for-the-badge" />
<img src="https://img.shields.io/badge/Infrastructure%20as%20Code-7B42BC?style=for-the-badge" />
<img src="https://img.shields.io/badge/Platform%20Engineering-0F766E?style=for-the-badge" />
<br><br>

**🔁 CI/CD & Observability**

<img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
<img src="https://img.shields.io/badge/JFrog%20Artifactory-40BE46?style=for-the-badge&logo=jfrog&logoColor=white" />
<img src="https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white" />
<br><br>

**💻 Languages**

<img src="https://skillicons.dev/icons?i=python,js,java,html,css,react&perline=6" />
<br><br>

**🏅 Certifications**

<img src="https://img.shields.io/badge/AWS%20Certified-Cloud%20Practitioner-FF9900?style=for-the-badge" />

</div>

### 🚀 Featured projects

<table>
<tr>
<td colspan="2" valign="top">

#### 🪰 [Mayfly](https://github.com/julianp15/mayfly) &nbsp;<sub>☁️ platform engineering</sub>
**Ephemeral AWS preview environments for every pull request.** Open a PR and GitHub Actions deploys an isolated Lambda + HTTP API stack, health-checks it and comments the live URL. Merge or close it and the stack is destroyed. A janitor sweeps anything stale.
Keyless auth via **GitHub OIDC**, least-privilege IAM scoped to `pr-preview-*`, per-PR concurrency, fork-safe.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square)
![CloudFormation](https://img.shields.io/badge/CloudFormation%20%2F%20SAM-FF4F8B?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🪤 [Tripwire](https://github.com/julianp15/tripwire) &nbsp;<sub>☁️ platform engineering</sub>
**Catches AWS infrastructure that drifted from its code, and resources nobody owns.** On a schedule it runs CloudFormation drift detection across every stack and checks required tags, then files a GitHub issue with a property-level diff (*in template* vs *in AWS now*). The issue closes itself once the drift is fixed.
Read-only by design, parallel scans, no alert spam, runs as a Lambda or a keyless GitHub Action.

![CloudFormation](https://img.shields.io/badge/CloudFormation%20Drift-FF4F8B?style=flat-square)
![Lambda](https://img.shields.io/badge/Lambda%20%2B%20EventBridge-FF9900?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 📍 [Reel Spots](https://github.com/julianp15/reel-spots) &nbsp;<sup>✨ newest</sup>
Share a food reel from your iPhone and it lands as a pin on your own map. **Claude** reads the caption, looks at the cover
picture or searches the web when the place isn't obvious, then geocodes it onto a searchable "places to try" map.

<a href="https://github.com/julianp15/reel-spots">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/julianp15/reel-spots/main/docs/screenshot-dark.png">
  <img alt="Reel Spots map with saved restaurants grouped by city" src="https://raw.githubusercontent.com/julianp15/reel-spots/main/docs/screenshot-light.png" width="100%">
</picture>
</a>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📈 [Python Crypto Trading Bot](https://github.com/julianp15/Python-Crypto-Trading-Bot)
Python bot that automates **ETH-USDC** trades on Coinbase Pro.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-222?style=flat-square)

</td>
<td width="50%" valign="top">

#### 💼 [microSales](https://github.com/julianp15/microSales)
A lightweight **sales CRM** built for microenterprises.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CRM](https://img.shields.io/badge/CRM-222?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⚛️ [React Portfolio](https://github.com/julianp15/reactPortfolio)
Personal portfolio site, iterated across [v1](https://github.com/julianp15/portfolioSite) → [v2](https://github.com/julianp15/portfoliositeV2) → React.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

</td>
<td width="50%" valign="top">

#### 📝 [Simple Blog](https://github.com/julianp15/onyx-sal-blogv1)
Hack Weekly team project: a simple blog app.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</td>
</tr>
</table>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%"/>

</div>
