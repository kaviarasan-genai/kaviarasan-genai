## Hi there 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=KAVIARASAN%20P&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Generative%20AI%20Engineer%20%7C%20Computer%20Vision%20%7C%20Deep%20Learning&descAlignY=62&descSize=16" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3000&pause=1000&color=70A5FD&center=true&vCenter=true&width=750&lines=Hi+%F0%9F%91%8B+I'm+Kaviarasan+P;Generative+AI+Engineer+%7C+Python+Developer;Building+CNNs%2C+Voice+Assistants+%26+LLM+Apps;Open+to+Full-Time+%26+Internship+Roles" alt="Typing SVG" /></a>

<img src="https://komarev.com/ghpvc/?username=kaviarasan-genai&label=Profile+Views&color=70a5fd&style=flat-square" alt="Profile views"/>

</div>

<img align="right" width="380" src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif"/>

from dataclasses import dataclass, field

@dataclass
class Kaviarasan:
    name: str = "Kaviarasan P"
    location: str = "Pondicherry, India 🇮🇳"
    degree: str = "B.Tech Information Technology (2022 - 2026)"
    role: str = "Aspiring Generative AI Engineer"
    stack: list[str] = field(default_factory=lambda: [
        "Python", "TensorFlow", "Keras", "OpenCV",
        "scikit-learn", "LangChain", "PyQt6", "SQL",
    ])
    currently_learning: list[str] = field(default_factory=lambda: [
        "RAG Pipelines", "AI Agents",
        "Tool / Function Calling", "LLM Applications",
    ])
    fun_fact: str = (
        "I built my own voice assistant, H.O.N.E.Y., "
        "and a CNN that spots drowsy drivers in real time"
    )

    def motto(self) -> str:
        return "Build it modular. Ship it production-ready."


if __name__ == "__main__":
    me = Kaviarasan()
    print(me.name, "-", me.role)
    print(me.motto())<br clear="right"/>

🛠️ Tech Stack

Languages

Show Image
Show Image

Frameworks & Libraries

Show Image
Show Image
Show Image
Show Image
Show Image
Show Image
Show Image

Data & Visualization

Show Image
Show Image
Show Image
Show Image

Tools & Platforms

Show Image
Show Image
Show Image
Show Image
Show Image

AI / ML Focus

Show Image
Show Image
Show Image
Show Image
Show Image
📊 GitHub Stats

<div align="center">
<a href="https://github.com/kaviarasan-genai">
<img height="180" src="https://github-readme-stats.vercel.app/api?username=kaviarasan-genai&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&bg_color=0d1117&title_color=70a5fd&icon_color=bf91f3&text_color=c9d1d9&border_radius=10" alt="GitHub Stats" />
</a>
<a href="https://github.com/kaviarasan-genai">
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kaviarasan-genai&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=70a5fd&text_color=c9d1d9&langs_count=8&border_radius=10" alt="Top Languages" />
</a>
</div>

<div align="center">
<img src="https://streak-stats.demolab.com?user=kaviarasan-genai&theme=tokyonight-duo&hide_border=true&background=0D1117&ring=70A5FD&fire=BF91F3&currStreakLabel=70A5FD&sideLabels=38BDAE&dates=8B949E&currStreakNum=C9D1D9&sideNums=C9D1D9&stroke=0D1117&border_radius=10" alt="GitHub Streak" />
</div>

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=kaviarasan-genai&theme=tokyo-night&bg_color=0d1117&color=70a5fd&line=bf91f3&point=38bdae&area=true&hide_border=true" alt="Activity Graph" />
</div>

🏆 Trophy Wall

<div align="center">
<img src="https://github-profile-trophy.vercel.app/?username=kaviarasan-genai&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=7&margin-w=4" alt="GitHub Trophies" />
</div>

💼 Experience

Fresher, graduating 2026. My hands-on experience comes from end-to-end AI projects.

<details>
<summary><b>🎙️ H.O.N.E.Y. — Personal AI Voice Assistant</b> &nbsp;|&nbsp; Flagship Project &nbsp;|&nbsp; Pondicherry, India</summary>

<br>

Python Speech Recognition TTS Wake Word Detection LLM APIs RAG Modular Architecture Git

Developed a modular, voice-enabled desktop AI assistant that accepts spoken commands, interprets intent, generates responses, and executes approved desktop tasks.
Built an end-to-end pipeline integrating speech recognition, wake-word detection, text-to-speech, LLM-based response generation, and command execution.
Implemented a permission management layer for sensitive actions such as file operations, application launching, and external integrations.
Created automation modules for file management, application control, Spotify integration, and language translation, with a foundation for RAG, contextual memory, function calling, and multi-step agent workflows.

</details>

<details>
<summary><b>🚗 Driver Drowsiness Detection System</b> &nbsp;|&nbsp; Flagship Project &nbsp;|&nbsp; Pondicherry, India</summary>

<br>

Python TensorFlow Keras CNN OpenCV NumPy Pandas Matplotlib ImageDataGenerator

Built a real-time driver safety system that detects drowsiness and yawning using computer vision and CNN-based classification.
Trained a TensorFlow/Keras CNN to classify eye state (open/closed) and detect yawning.
Processed live video frames with OpenCV, using preprocessing and augmentation via ImageDataGenerator.
Implemented consecutive-frame risk monitoring to reduce false alerts and trigger audio warnings, plus prototype parking-trigger logic for automated safety response.

</details>

🚀 Featured Projects

<div align="center">

Project	Stack	Highlights
🎙️ H.O.N.E.Y. Voice Assistant	Python, Speech Recognition, TTS, LLM APIs, RAG	Modular wake-word → LLM → command pipeline with a permission layer for sensitive actions, and Spotify, file, app, and translation modules
🚗 Driver Drowsiness Detection	TensorFlow, Keras, CNN, OpenCV	Real-time eye-state and yawn classification with consecutive-frame risk logic to cut false alerts, audio warnings, and parking-trigger prototype
🫁 Lung Cancer Prediction	TensorFlow, Keras, CNN	CNN-based image classification on medical imaging data
💳 Credit Card Fraud Detection	Scikit-learn, Random Forest	Class-imbalance handling with precision, recall, and F1 evaluation

</div>

🎖️ Achievements

<div align="center">

	Achievement	Details
📜	Python Programming	Certified by Techpanda (2026)
🤖	Generative AI, ML & Deep Learning	Certified by Techpanda (2026)
🧪	10+ AI/ML Projects Built	CNNs, Random Forest, Decision Tree, SVM, Naive Bayes, KNN, Logistic and Linear Regression
👁️	Real-Time Computer Vision	Live video-frame inference pipeline with OpenCV and CNNs
⚡	Immediate Joiner	Open to full-time and internship roles

</div>

🎓 Education

<div align="center">

Degree	Institution	Year	Score
B.Tech — Information Technology	RAAK College of Engineering and Technology, Pondicherry	2022 – 2026	—

</div>

🌱 Currently Learning
text
🧱 RAG Pipelines          → Embeddings → Vector Stores → Retrieval → Contextual Memory
🤖 AI Agents              → Tool / Function Calling → Multi-step Workflows
🧠 LLM Applications       → Prompt Engineering → LangChain → API Integration
👁️ Computer Vision        → Real-time Inference → Model Optimization
🚢 Production AI          → Backend APIs → Deployment → Scalable Architecture
📫 Let's Connect

<div align="center">

LinkedIn
GitHub
Email

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&animation=twinkling" width="100%"/>

Notes before you publish:

Your resume's email reads "kaviarasan021104@gmail.com", which looks like a duplicated string. I used kaviarasan021104@gmail.com, so please confirm it.
Your resume has no work experience, so I presented your two flagship projects in the expandable experience blocks.
It also has no hackathons, LeetCode stats, or CGPA, so the achievements table uses your certifications and projects, and the Score column is a dash. Add your CGPA there if you want it shown.
The project links point to your repositories tab. Replace them with direct repo URLs once you decide which repos to feature.
Save this as README.md in a public repo named kaviarasan-genai, the same as your username.
