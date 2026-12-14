<h1 align="center">RecruitScrape</h1>

<p align="center">
  <b>Evidence-backed candidate screening for recruitment agencies.</b><br/>
  A Chrome extension and web app that checks a candidate profile against a job, requirement by requirement, and quotes the line that proves each one.
</p>

<p align="center">
  <a href="https://www.recruitscrape.com"><img src="https://img.shields.io/website?url=https%3A%2F%2Fwww.recruitscrape.com&label=recruitscrape.com&up_message=live&style=flat-square" alt="Website status" /></a>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL%20%2F%20Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="PostgreSQL / Supabase" />
  <img src="https://img.shields.io/badge/Chrome%20Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Extension" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
</p>

<p align="center">
  👉 <a href="https://www.recruitscrape.com"><b>recruitscrape.com</b></a>
</p>

<p align="center">
  <a href="https://www.recruitscrape.com"><img src="assets/recruitscrape-1.jpg" alt="RecruitScrape Chrome extension screening a candidate profile" width="760" /></a>
</p>

## What it does

- The **Chrome extension** checks the profile a recruiter already has open against a job, requirement by requirement, and quotes the line that proves each one
- **Job management**, team workspaces and subscriptions in the web dashboard
- Branded, client-ready **PDF submissions** and a client portal

<table>
  <tr>
    <td><img src="assets/recruitscrape-2.jpg" alt="Every requirement checked with the quote that proves it" width="380" /></td>
    <td><img src="assets/recruitscrape-4.jpg" alt="Branded candidate submission and client portal" width="380" /></td>
  </tr>
</table>

## How it's built

- **Monorepo** (npm workspaces): a **Next.js** (App Router) dashboard and API, and a **Manifest V3** Chrome extension built with React and Vite
- **Auth:** the web app uses cookie sessions; the extension signs in, keeps its session in `chrome.storage` and calls the API with a bearer token
- **PostgreSQL row-level security** (Supabase): every API query runs as the signed-in user
- **Credits** change only through a transactional `SECURITY DEFINER` database function that updates the balance and inserts the record in one step, so concurrent requests can't overspend
- AI-assisted requirement matching on the server

## About

Built and run by **[Sushil Ambekar](https://github.com/SushilAmbekar)**, Pune, India. The source code is private; this repository describes the product.
