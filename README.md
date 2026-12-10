<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A66C2,50:6A5ACD,100:FF6B6B&height=190&section=header&text=Navina%20Ganapathy%20Amuthan&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=AI%20Product%20and%20Implementation%20%C2%B7%20Dublin&descAlignY=58&descSize=18&animation=fadeIn" alt="Navina Ganapathy Amuthan, AI Product and Implementation, Dublin" width="100%" />
</p>

<p align="center">
  <a href="https://navinaamuthan.vercel.app">
    <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=8B7BFF&center=true&vCenter=true&width=760&height=44&lines=I+build+AI+that+cites+its+sources.;MSc%2C+Trinity+College+Dublin+%C2%B7+Distinction;AIEF%3A+grounded+AI+governance+assessment;Grand+Finalist+%C2%B7+Google+Cloud+Agentic+AI+Hackathon" alt="I build AI that cites its sources. MSc, Trinity College Dublin, Distinction." />
  </a>
</p>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B6B?style=for-the-badge&logo=safari&logoColor=white)](https://navinaamuthan.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/navinagamuthan/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:navinagamuthan@gmail.com)

</div>

<p align="center">
  <img src="./assets/terminal.svg" width="100%" alt="Terminal: whoami. Navina Ganapathy Amuthan, AI product and implementation, Dublin. MSc Computer Science (Intelligent Systems), Trinity College Dublin, Distinction. Shipped AIEF, IGNITRIX, AuditAI, Ready72 and Few-Shot Explorer. Focus: AI that cites its sources." />
</p>

<details>
<summary><b>The longer version</b></summary>
<br>

I build AI systems, ship products to real users, and think hard about whether they actually work, technically and for people.

I hold an **MSc in Computer Science (Intelligent Systems)** from **Trinity College Dublin** with Distinction. My dissertation, **AIEF**, is a working framework that assesses AI systems against the EU AI Act and three other governance frameworks, with every finding traced to a cited source. Before Trinity I was a **Product Engineer, Implementation** at **E2open**, delivering enterprise supply-chain SaaS for 3 Fortune 500 customers across 120+ countries, and a **Product Manager for AI/ML** at **iQube**, where I ran the roadmap for 4 AI products.

I sit where AI engineering, product delivery and responsible AI meet. In the same week I can write Python and SQL, build an agentic prototype, and check a system against the EU AI Act. Based in **Dublin, Ireland**.

</details>

<img src="./assets/impact.svg" width="100%" alt="Impact: ML model efficiency +80% at E2open; CSAT 3.2 to 4.6 at iQube; 0.99 retrieval recall on AIEF; top 0.5% of 50,000+ at the Google Cloud Agentic AI Hackathon." />

---

## What I Have Built

### AIEF: AI governance assessment that cites its sources
<sub>MSc dissertation · research prototype · supervised by Dave Lewis</sub>

<img src="./assets/aief-graph.svg" width="100%" alt="AIEF pipeline: a free-text AI system description goes through an OWL knowledge graph queried with SPARQL, checked against the EU AI Act, TCD REAMS, Horizon Europe and ACM/NeurIPS, mapped to the EU Charter of Fundamental Rights, and returns findings with cited sources. 0.99 retrieval recall." />

[![Repo](https://img.shields.io/badge/Code-ai--ethics--framework--tool-181717?style=flat&logo=github)](https://github.com/navinaamuthan/ai-ethics-framework-tool)
[![Demo](https://img.shields.io/badge/Live_demo-aief.vercel.app-000000?style=flat&logo=vercel)](https://aief.vercel.app)
[![Ontology](https://img.shields.io/badge/Ontology-w3id.org%2Faief-4B8BBE?style=flat)](https://w3id.org/aief/)

<details>
<summary>How it works</summary>
<br>

An ontology-backed knowledge graph and LLM pipeline that checks a free-text description of an AI system against four frameworks at once, mapped to the EU Charter of Fundamental Rights. Retrieval is keyword SPARQL over the graph, reaching **0.99 retrieval recall** on Llama 3.1 8B and Llama 3.3 70B. With the graph removed, the model produced no real citations and invented incidents, which is the point of grounding it.

</details>

### IGNITRIX: two agents argue before you see an answer
<sub>Grand Finalist, Google Cloud Agentic AI Hackathon · top 0.5% of 50,000+ · built in 48 hours</sub>

<img src="./assets/ignitrix.svg" width="100%" alt="IGNITRIX: Maya, a diagnostic agent, and Nash, an adversarial strategy agent, challenge each other's reasoning with context from FI Money MCP; a collaboration engine produces the validated output." />

Two adversarial AI agents (Maya and Nash) challenge each other's financial reasoning before producing a validated output. FI Money MCP acts as a structured retrieval layer, so each agent fetches only the context it needs instead of ingesting full data dumps. Built end to end in 48 hours.

[![Repo](https://img.shields.io/badge/Code-ignitrix-181717?style=flat&logo=github)](https://github.com/navinaamuthan/ignitrix-financial-dual-agent-ai)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=flat&logo=google&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)

### More builds

<details>
<summary><b>AuditAI</b> · bias and risk detection for credit models</summary>
<br>

Audits a credit-risk model on the German Credit dataset for fairness across protected attributes (statistical parity, disparate impact, equal opportunity), classifies it under the EU AI Act risk tiers, and generates a structured audit report with an LLM, shown in an interactive dashboard.

[![Repo](https://img.shields.io/badge/Code-audit--ai-181717?style=flat&logo=github)](https://github.com/navinaamuthan/audit-ai)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)

</details>

<details>
<summary><b>Ready72</b> · power-outage resilience planner · <i>Build for Ireland hackathon</i></summary>
<br>

Built with OpenAI x Give(a)Go x Dogpatch Labs in a team of four. Turns the government's emergency booklet into a cited, household-specific plan. I built the AI planner and the grounding verifier, handled integration and led the pitch; the verifier caught planted faults in adversarial testing.

[![Demo](https://img.shields.io/badge/Live_demo-ready72-000000?style=flat&logo=vercel)](https://ready72-five.vercel.app)

</details>

<details>
<summary><b>Few-Shot Learning Explorer</b> · interactive prompting lab</summary>
<br>

Streamlit app for exploring zero-, one- and few-shot prompting with LLMs, with real-time prompt construction, performance analysis, and token and cost tracking.

[![Repo](https://img.shields.io/badge/Code-few--shot--llms-181717?style=flat&logo=github)](https://github.com/navinaamuthan/Few_Shot_Learning_with_LLM-s)
[![App](https://img.shields.io/badge/Streamlit_app-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://fewshotlearningwithllms.streamlit.app/)

</details>

---

## Experience

<img src="./assets/timeline.svg" width="100%" alt="Career timeline 2020 to 2026: BE at Anna University; Product Manager for AI/ML at iQube; Omdena, Samsung R&D and IIT Madras research roles; White House India; E2open; MSc at Trinity College Dublin; LEWAP and RetailCache project leads. Grand Finalist at Smart India Hackathon 2022 and Google Cloud Agentic AI Hackathon 2025." />

<details>
<summary><b>Roles and impact, in detail</b></summary>
<br>

| Role | Company | Impact |
|---|---|---|
| Product Engineer, Implementation | E2open | 3 Fortune 500 customers, 120+ countries; ML model efficiency +80%, delivery cycles −25% |
| Project Lead | RetailCache, Dublin | Customer sentiment research, loss-based market sizing model and white paper in one deliverable |
| Project Lead | pS-Eau x LEWAP (UNESCO-backed platform) | Scope grown from 3 to 5 deliverables on the original timeline, team of 5 |
| Business Analyst | White House India | Forecasting models on production and inventory data |
| Product Manager, AI/ML | iQube | 4 AI products shipped to 10,000+ users, CSAT 3.2 to 4.6 |
| Generative AI & Data Research Intern | Samsung R&D Institute India | Production algorithm performance +65% on a generative AI chatbot |
| Research Intern | IIT Madras | 92% predictive accuracy on 500+ records (Random Forest, XGBoost) |
| ML Lead | Omdena Lublin Chapter | Conversational AI shipped to 500+ users |


</details>

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,nextjs,nodejs,cs,dotnet,sklearn,aws,azure,gcp,firebase,docker,git&perline=15" alt="Python, TypeScript, JavaScript, React, Next.js, Node.js, C#, .NET, scikit-learn, AWS, Azure, Google Cloud, Firebase, Docker, Git" />
</p>

<div align="center">

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=flat&logo=google&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![ServiceNow](https://img.shields.io/badge/ServiceNow-62D84E?style=flat&logo=servicenow&logoColor=white)
![EU AI Act](https://img.shields.io/badge/EU_AI_Act-003399?style=flat)
![GDPR](https://img.shields.io/badge/GDPR_Certified-0A66C2?style=flat)

</div>

---

## Achievements

- **Google Cloud Agentic AI Hackathon**: Grand Finalist, top 0.5% of 50,000+
- **Bloomberg BPuzzled**: Winner, Trinity College Dublin
- **Smart India Hackathon**: Grand Finalist, outperformed DRDO benchmarks by 15%
- **AWS She Builds Mentorship Program 2026**: mentee
- **IEEE Women in Engineering**: Chapter Chair, 15+ workshops across 8 schools, participation up 40%
- **Trinity Career Skills Award**, MSc 2025-26
- **Class Representative and Postgraduate STEM Convenor**, Trinity College Dublin, representing 300+ students
- **ICT YouthTalk Competition**: Regional Winner, South India
- **FemTechConf**: Women in Tech Ambassador

---

<details>
<summary><b>Certifications</b></summary>
<br>

![GDPR](https://img.shields.io/badge/GDPR_Compliance-LinkedIn_Learning_2026-0A66C2?style=flat&logo=linkedin&logoColor=white)
![Microsoft](https://img.shields.io/badge/MTA_Python_98--381-Microsoft-0078D4?style=flat&logo=microsoft&logoColor=white)
![IBM](https://img.shields.io/badge/Python_for_Data_Science-IBM-054ADA?style=flat&logo=ibm&logoColor=white)
![IBM](https://img.shields.io/badge/Deep_Learning_Fundamentals-IBM-054ADA?style=flat&logo=ibm&logoColor=white)
![UC San Diego](https://img.shields.io/badge/ML_with_Big_Data-UC_San_Diego-003A70?style=flat)

</details>

---

## Writing & Thinking

Outside the code, I write about intersectional psychology, the social effects of technology, and sometimes poetry.

---

> *"It is not the critic who counts. The credit belongs to the person who is actually in the arena."*
> — Theodore Roosevelt

---

[![Portfolio](https://img.shields.io/badge/See_my_work-FF6B6B?style=flat&logo=safari&logoColor=white)](https://navinaamuthan.vercel.app)
[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/navinagamuthan/)
[![Email](https://img.shields.io/badge/Get_In_Touch-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:navinagamuthan@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF6B6B,50:6A5ACD,100:0A66C2&height=110&section=footer" alt="" width="100%" />
