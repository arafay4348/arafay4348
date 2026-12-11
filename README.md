<!-- Banner -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,50:0f1f3d,100:12305a&height=220&section=header&text=Abdul%20Rafay&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Student%20%7C%20Machine%20Learning%20%7C%20NLP&descSize=18&descAlignY=58" alt="Abdul Rafay banner" />

<a href="https://github.com/arafay4348">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=640&lines=BS+Artificial+Intelligence+Student;Intern+%40+LimeOX+LLC;Learning+Data+Science+%26+Machine+Learning;Built+an+End-to-End+News+Classifier+with+RoBERTa" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/abdulrafay270"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/arafay4348"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<img src="https://komarev.com/ghpvc/?username=arafay4348&label=Profile%20views&color=38bdf8&style=for-the-badge" alt="Profile views" />

</div>

---

## 👋 About Me

I'm **Abdul Rafay**, a 7th-semester **BS Artificial Intelligence** student at **Superior University, Sargodha Campus**, and currently an **intern at LimeOX LLC**.

- 🎓 Studying AI and building real projects alongside my coursework
- 🔭 Working through a structured path: **web scraping → data science → machine learning → deep learning**
- 📰 Built an **end-to-end news classification pipeline**: from scraping 65k articles to a fine-tuned **RoBERTa** model
- 🌱 Next up: turning my models into simple apps with **Streamlit / Gradio**


---

## 🧩 Featured Project

### 📰 News Classification Pipeline
An end-to-end NLP pipeline that **scrapes news articles, cleans them, summarises them with an LLM, discovers topics without labels, names them with an LLM, and trains a transformer classifier** that sorts any new article into one of **11 categories**. Built for the **LimeoX Capital AI/ML Pre-Internship Program**.

| | |
|---|---|
| **Data collection** | **65,006** articles from **24** news websites (RSS + crawling, static + Selenium) |
| **Cleaning** | **58,079** articles after removing junk pages, duplicates, broken encoding and boilerplate |
| **Summarisation** | Mistral Nemo (open-source LLM) via OpenRouter, ≤ 5 sentences per article |
| **Embeddings** | `all-MiniLM-L6-v2` sentence embeddings (384-D) |
| **Topic discovery** | KMeans (15 clusters, HDBSCAN compared), named into 11 categories by Llama 3.3 70B + manual review |
| **Classifier** | **RoBERTa-base**, fine-tuned with weighted cross-entropy for class imbalance |
| **Results** | **88.8% test accuracy**, macro-F1 **0.887** on 5,808 unseen articles |
| **Training** | Google Colab (T4 GPU, mixed precision) |

```text
Scrape ──► Clean ──► Summarise (LLM) ──► Embed ──► Cluster ──► Label (LLM) ──► Fine-tune RoBERTa ──► 88.8% accuracy
```

**Categories:** Politics · World Affairs · Economy · Business & Markets · Technology & AI · Gadgets & Deals · Science · Health · Entertainment · Sports · Crime & Violence

**Stack:** `Python` · `PyTorch` · `Hugging Face Transformers` · `sentence-transformers` · `scikit-learn` · `UMAP` · `Selenium` · `BeautifulSoup` · `trafilatura` · `pandas`

👉 [View repository](https://github.com/arafay4348/News-Classification)

---

## 📚 What I'm Learning & Practicing

| Area | What I've been doing |
|---|---|
| 🕷️ **Web scraping** | Scraping e-commerce product data with **BeautifulSoup** and **Selenium** (smart-watch store, Alibaba search results) and large-scale news scraping |
| 📊 **Machine learning** | **Linear and multiple regression** in scikit-learn on an insurance cost dataset, with MAE / MSE / RMSE / R² evaluation |
| 🧪 **Feature engineering** | Categorical encoding, interaction and polynomial terms, target transforms, **Ridge regression** |
| 🗞️ **NLP** | LLM summarisation, sentence embeddings, unsupervised clustering, fine-tuning **RoBERTa** for text classification |
| 🧠 **Next** | Deep learning, then Streamlit / Gradio apps |

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn,git,github,vscode&perline=8" alt="Tech stack icons" />

<br/><br/>

<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
<img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="BeautifulSoup" />
<img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
<img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras" />
<img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Google Colab" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />

</div>

---

## 🗺️ My Learning Roadmap

```text
Web Scraping  ──►  Data Science  ──►  Machine Learning  ──►  Deep Learning  ──►  Streamlit / Gradio Apps
    ✅                 ✅                   ✅           🔄 in progress              ⏭️ then
```

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=arafay4348&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=arafay4348&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=arafay4348&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

---

## 🤝 Let's Connect

I'm open to learning from others, collaborating on AI/ML projects, and internship or entry-level opportunities in AI and data science.

<div align="center">

<a href="https://www.linkedin.com/in/abdulrafay270"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:12305a,50:0f1f3d,100:0b1220&height=100&section=footer" alt="footer" />

</div>
