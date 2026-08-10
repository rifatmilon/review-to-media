<div align="center">

# 🎥 ReviewToMedia

### Autonomous Video Generation & Omnichannel Publishing Pipeline from Google Maps Reviews

[![n8n](https://img.shields.io/badge/Powered%20By-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![xAI](https://img.shields.io/badge/AI%20Engine-xAI%20Grok-000000?style=for-the-badge)](https://x.ai/)
[![Shotstack](https://img.shields.io/badge/Video%20Engine-Shotstack-101114?style=for-the-badge)](https://shotstack.io/)
[![Google Workspace](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge&logo=google&logoColor=white)]()

<br/>

> **ReviewToMedia** is an enterprise-grade, fully autonomous pipeline that transforms static text-based Google Maps reviews into cinematic, fully voiced, and dynamically edited short-form videos. 
> - **Ingestion:** Aggregates high-quality restaurant reviews via SerpAPI, filtering for complete metadata and authentic food photography.
> - **Asset Sourcing:** Dynamically fetches and validates restaurant interior photos using Google Images and a strict Grok-4 interior selector.
> - **Generative Scripting:** Leverages the xAI Grok LLM to synthesize a dynamic, conversational script based exclusively on the reviewer's authentic experience, written for a consistent male and female avatar duo.
> - **Cinematic Synthesis:** Prompts the `grok-imagine-video` engine to generate hyper-realistic, 9:16 vertical video scenes using the actual food, interior photographs, and persistent character avatars as visual anchors.
> - **Assembly & Publishing:** Compiles the clips, generates custom platform thumbnails, and automatically distributes the final render to Instagram Reels, YouTube Shorts, and TikTok.

<br/>

</div>

---

## ⚡ Core Architecture & Workflows

![n8n Workflow Architecture](images/n8n-workflow.png)

### 📍 1. Data Ingestion & Deduplication
Powered by **SerpAPI**, the system queries a specific Google Maps contributor feed to aggregate recent restaurant reviews. It extracts the raw review text, geolocation data, and user-uploaded food photography. 
The system cross-references a centralized **Google Sheets** database to silently skip duplicates, ensuring no review is ever converted into a video twice.

![Google Maps Review Source](images/google-maps-review.png)

---

### 🖼️ 2. Dynamic Interior Photo Sourcing
To provide a cinematic establishing shot, the system utilizes **SerpAPI (Google Images Light)** to query the restaurant's name, city, and country for interior photos. 
It fetches the top results, validates their file sizes and mime types (`image/*`) via HTTP `HEAD` requests, and feeds the valid URLs into a specialized **xAI Grok-4** model. This model acts as a strict interior photo selector, filtering out close-ups of food or exteriors, and explicitly returning the single best high-quality image of the restaurant's dining space.

---

### 🧠 3. AI Script & Prompt Engineering (xAI Grok)
The raw JSON payload is passed to the **xAI (`grok-4-1-fast-non-reasoning`)** model. Acting as a creative director, the LLM processes a highly engineered prompt to generate a 6-scene conversational script. 
- **Strict Adherence:** The LLM is restricted to discussing *only* the edible portions of the meal, preventing the hallucination of inedible garnishes or shells. It assigns dialogue to a consistent male and female character duo.
- **Dynamic Prompting:** The n8n workflow dynamically injects the actual URLs of the scraped Google Maps food images, the interior photo, and persistent male/female avatar reference images into the prompt schema. This maps specific visual anchors to specific scenes (e.g., the avatars in the interior for Scene 1).

---

### 🎬 4. Video Synthesis (xAI Imagine)
The system enters a heavy parallel-processing loop, calling the **`grok-imagine-video`** API to render 6 discrete cinematic clips. 
- The generation enforces persistent character identity across all scenes using the avatar references, maintaining identical faces, clothing, and body proportions.
- It also enforces hyper-realistic human motion (natural eye blinking, subtle breathing) and locks the aspect ratio to `9:16`.
- The system employs resilient error-handling and automated `Wait` nodes to monitor the asynchronous rendering status of all 6 scenes simultaneously without timing out the workflow.

---

### 🎨 5. Custom Thumbnail Generation
While the video is rendering, the workflow sends the parsed restaurant name and short address to a custom microservice (`/generate-thumbnail`). This external service programmatically generates highly optimized, text-overlay thumbnails specific to **YouTube Shorts** and **Instagram Reels**.

---

### 🎞️ 6. Cinematic Assembly (Shotstack)
Once all raw clips are successfully generated, the pipeline structures a complex JSON timeline and sends it to the **Shotstack Video Editor API**. 
The Shotstack engine compiles the 6 generated clips, appends a pre-rendered Call-To-Action (CTA) outro video, applies cinematic transitions, and overlays background music perfectly timed to the 60-second duration.

---

### 🚀 7. Omnichannel Social Publishing
The final `MP4` URL, along with the custom generated thumbnails, is routed to the `Upload Post` node (social distribution API). The system automatically syndicates the cinematic reel, complete with generated localized hashtags and titles, directly to **TikTok**, **Instagram Reels**, and **YouTube Shorts**.
- **AI Compliance:** YouTube Shorts uploads are explicitly flagged with `youtubeContainsSyntheticMedia: true` to adhere to platform policies regarding AI-generated content.

![Upload Post Engine](images/upload-post-engine.png)

---

## 📱 Publishing Delivery Examples

The ultimate goal of ReviewToMedia is completely hands-free content creation. Below are video samples generated by the pipeline along with the final live output on target platforms:

### 🎬 Generated Video Samples

<div align="center" style="display: flex; justify-content: center; align-items: center; gap: 16px; flex-wrap: wrap;">
  <video src="videos/sample-0.mp4" controls style="max-height: 420px; width: auto; border-radius: 8px;"></video>
  <video src="videos/sample-1.mp4" controls style="max-height: 420px; width: auto; border-radius: 8px;"></video>
</div>

<br/>

### 📲 Live Platform Delivery

<div align="center" style="display: flex; justify-content: center; align-items: center; gap: 16px;">
  <img src="images/instagram-reel.png" alt="Instagram Reel Delivery" style="max-height: 380px; width: auto;" />
  <img src="images/youtube-short.png" alt="YouTube Short Delivery" style="max-height: 380px; width: auto;" />
</div>

---

## 🛠️ Technical Stack

| Component | Technology | Role |
|:---|:---|:---|
| **Orchestration** | [n8n](https://n8n.io/) | Hosts the complex asynchronous API polling and microservice logic. |
| **Data Ingestion** | SerpAPI | Extracts high-fidelity reviews and interior images from Google Maps & Images. |
| **Script & Photo AI** | xAI Grok-4 | Generates conversational scripts and acts as an image-validation judge. |
| **Video AI** | Grok Imagine Video | Synthesizes the photorealistic 9:16 video clips based on prompts. |
| **Thumbnails** | Custom API | Generates stylized thumbnail overlays for target platforms. |
| **Video Compilation** | Shotstack API | Assembles clips, music, and transitions into a final, deployable MP4. |
| **Social Distribution** | Upload Post Node | Pushes the finalized MP4 natively to Instagram, YouTube, and TikTok. |
| **State Management** | Google Sheets API | Centralized database tracking generated videos and preventing duplicates. |

---

## 🔒 Safety, Privacy & Compliance

- **LLM Hallucination Guards:** The xAI prompt is deeply engineered with strict negative constraints, ensuring the AI strictly utilizes the provided reference images and never hallucinates fake dishes or impossible physics.
- **API Rate Limiting:** The pipeline utilizes calculated asynchronous `Wait` nodes and webhooks to prevent overwhelming the xAI generation endpoints, ensuring stable parallel rendering.
- **Platform Integrity:** Automatically signals synthetic content generation flags during publishing to comply with YouTube's Terms of Service.

---

## 🚀 Getting Started

### Prerequisites
- An active n8n instance.
- API Keys for **SerpAPI**, **xAI**, **Shotstack**, and **Upload Post**.
- A connected **Google Workspace** account with Sheets API enabled.

### Setup & Installation

**1. Get the repository from the author**
To get access to the official project files and custom n8n configurations, please contact the author ([Md. Rifat Aknda](https://github.com/rifatmilon)) directly. Once you receive the project directory, navigate into it:
```bash
cd reviewtomedia
```

**2. Import the workflows into n8n**
- Open your n8n dashboard.
- Go to **Workflows** → **Import from File**.
- Import the `ReviewToMedia.json` workflow.

**3. Configure Credentials**
Assign the following credentials in your n8n workspace:
- `xAI API`
- `Shotstack API`
- `SerpAPI`
- `Upload Post account`
- `Google Sheets OAuth2 API`

**4. Execute the Pipeline**
Enable the schedule trigger to automatically convert recent Google Maps reviews into viral social media videos!

---

## 📄 License

This project is licensed under a **Non-Commercial & Educational License** — see the [LICENSE](LICENSE) file for details.

-   **Allowed:** Free use, modification, distribution, and study for personal, research, academic, and educational purposes.
-   **Prohibited:** Commercial use, distribution, or integration into commercial property products without explicit written permission from the author.

---

## 👤 Author

<div align="center">

**Md. Rifat Aknda**

*AI/ML Engineer · AI/ML & IoT Researcher*

[![GitHub](https://img.shields.io/badge/GitHub-rifatmilon-181717?style=for-the-badge&logo=github)](https://github.com/rifatmilon)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md.%20Rifat%20Aknda-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/rifatmilon/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Md.%20Rifat%20Aknda-4285F4?style=for-the-badge&logo=googlescholar)](https://scholar.google.com/citations?user=qPC0U2gAAAAJ)

</div>
