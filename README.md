<p align="center">
  <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg">
      <img alt="Yash Khairnar, Technical Lead, AI Engineer and Forward Deployed Engineer at IBM in Atlanta. I build systems that catch AI regressions before release and recover interrupted workflows." src="./assets/masthead-light.svg" width="840">
    </picture>
</p>

<p align="center">
  <a href="./portfolio/Yash_Khairnar_Portfolio.pdf"><strong>Portfolio deck (PDF)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://yashk3105.github.io"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://yashk3105.github.io/resume/Yash_Khairnar_Resume.pdf">Résumé</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yashkhairnar">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:yashk3105@gmail.com">Email</a>
</p>

---

5+ years building production AI applications, data platforms and the backend systems behind them, mostly in healthcare. Before IBM, Developer Senior at Elevance Health, where I built about 29 services used by 500+ technical employees.

## At work

**IBM · Technical Lead.** Evaluation pipelines that catch AI regressions an average score hides; clinical AI agents that explain data discrepancies while patient data stays inside Snowflake; and claims processing moved to AWS while the existing system keeps running.

**Elevance Health · Developer Senior.** The data pipelines, batch jobs and dashboards behind claims adjudication.

## The portfolio

<table>
  <tr>
    <td width="34%"><a href="./portfolio/Yash_Khairnar_Portfolio.pdf"><strong>Portfolio deck</strong></a><br><sub>PDF · 9 pages</sub></td>
    <td>Four case studies with their architecture diagrams and the key decision behind each: AI agent evaluation, Black Swan, clinical AI over Snowflake, and claims modernization on AWS.</td>
  </tr>
  <tr>
    <td><a href="https://yashk3105.github.io"><strong>Interactive website</strong></a><br><sub>yashk3105.github.io</sub></td>
    <td>The same case studies, plus an architecture lab where you can make a system fail and watch it recover.</td>
  </tr>
</table>

## Black Swan: what happens when a model stops mid-task?

<p align="center">
  <a href="https://github.com/yashk3105/black-swan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/black-swan-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/black-swan-light.svg">
      <img alt="Black Swan, a multi-model AI workflow platform: open the project page" src="./assets/black-swan-light.svg" width="840">
    </picture>
  </a>
</p>

[**Black Swan**](https://github.com/yashk3105/black-swan) is my personal project: a multi-model AI workflow platform that runs Claude, ChatGPT, Gemini and a local Qwen model as one system. When a model reaches its usage limit, another takes over. After a crash, the interrupted job resumes from its last checkpoint. And no AI output is accepted until it has been checked. Covered by **2,600+ automated tests**.

<p align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/black-swan-flow-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/black-swan-flow-light.svg">
      <img alt="Black Swan's flow: a workflow job with its state checkpointed in PostgreSQL goes to a model router that fails over between Claude, ChatGPT, Gemini and a local Qwen model, then through an output gate that checks the AI's answer, and only checked output is saved. A dashed loop shows failover on usage limits and crash recovery from the last checkpoint." src="./assets/black-swan-flow-light.svg" width="840">
    </picture>
</p>

`Python` `FastAPI` `PostgreSQL` `Next.js` `TypeScript` `MCP` &nbsp;·&nbsp; [Read the Black Swan write-up →](https://github.com/yashk3105/black-swan)

## What I work with

| Area | Tools |
|---|---|
| **AI** | Claude on Amazon Bedrock, LangChain, multi-agent systems, MCP, local LLMs |
| **Backend** | Python, FastAPI, Java, PostgreSQL |
| **Data** | Snowflake, Databricks, Teradata, AWS Glue |
| **Frontend** | Next.js, React, TypeScript, Streamlit |

<details>
  <summary><strong>Earlier projects</strong></summary>
  <br>

- [Gold price forecasting](https://github.com/yashk3105/mcx-gold-price-prediction): neural networks against a one-line baseline, and why the baseline won
- [GDP analysis](https://github.com/yashk3105/gdp-analysis): which factors best explain a country's income

</details>
