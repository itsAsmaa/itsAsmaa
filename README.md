<!-- Repo: itsAsmaa/itsAsmaa  ->  save as README.md. Optional: add snake.yml at .github/workflows/snake.yml -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:0f0c29,50:6a11cb,100:2575fc&text=ASMAA%20FARES&fontColor=ffffff&fontSize=60&fontAlignY=45&desc=my%20profile%2C%20but%20make%20it%20a%20testbench&descAlignY=68&descSize=18" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1100&color=2575FF&center=true&vCenter=true&width=720&lines=assert+(asmaa.coffee+%7C-%3E+asmaa.ships_code);Training+a+model+to+hear+how+you+feel+%F0%9F%8E%A7;Birzeit+University+%C2%B7+Ramallah+%F0%9F%87%B5%F0%9F%87%B8" />

</div>

---

## 🧪 `tb_asmaa.sv`: the only testbench where I'm the DUT

```systemverilog
class Asmaa;
  string name      = "Asmaa Fares";
  string degree    = "B.Sc. Computer Systems Engineering, Birzeit (2026)";
  string home      = "Ramallah, Palestine";
  string languages[] = '{"English", "Arabic"};
  string side_a    = "AI/ML: speech + vision + LLM evaluation";
  string side_b    = "Hardware: SystemVerilog design & verification";

  // things that must ALWAYS hold
  property curious;      @(posedge day) new_problem |-> ##[0:2] reading_docs;   endproperty
  property ships;        @(posedge day) idea        |-> ##[1:7] working_demo;   endproperty
  property teaches;      @(posedge week) learned    |-> ##1    explained_to_others; endproperty

  assert property (curious && ships && teaches) else $fatal("not me");
endclass

// coverage goals
covergroup growth;
  models      : coverpoint skill {bins ml = {CNN, RNN, Transformer, Multimodal};}
  silicon     : coverpoint skill {bins hw = {RISC_Pipeline, UVM, Assertions, BMU};}
  cross models, silicon;   // <- this cross is where I live
endgroup
```

---

## 🧬 Pipeline I'm obsessed with

```mermaid
flowchart TB
    subgraph AUD["🎤 Audio branch (speech emotion)"]
        direction TB
        A1["Live mic / audio file"] --> A2["Noise gate"]
        A2 --> A3["Pre-emphasis 0.97"]
        A3 --> A4["Voice activity detection"]
        A4 --> A5["3 s window · 44.1 kHz"]
        A5 --> A6["Feature extraction<br/>40 MFCC mean+std · chroma · mel<br/>ZCR · RMS = 162 features"]
        A6 --> A7["SelectKBest 162 → 80"]
        A7 --> A8["StandardScaler"]
        A8 --> A9["Voting ensemble<br/>SVM + Random Forest"]
        A9 --> A10["Calibration layer<br/>class-weight fix for disgust"]
    end

    subgraph FAC["🙂 Face branch (visual emotion)"]
        direction TB
        F1["Webcam frames"] -.-> F2["Face detection"]
        F2 -.-> F3["Crop + align + normalize"]
        F3 -.-> F4["Face emotion model"]
    end

    A10 --> D{"Multimodal<br/>fusion"}
    F4 -.-> D
    D --> E["😊 Top-2 emotion pair<br/>28 combinations"]
    E --> G["Gradio app<br/>live mic · file upload · report"]
    G --> H["Session report<br/>CSV · Excel · PDF + charts"]

    classDef audio fill:#1a1a2e,color:#fff,stroke:#6a11cb
    classDef face fill:#1a1a2e,color:#fff,stroke:#2575fc,stroke-dasharray: 4 3
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 audio
    class F1,F2,F3,F4 face
    style D fill:#6a11cb,color:#fff,stroke:#2575fc
    style E fill:#2575fc,color:#fff
    style G fill:#1a1a2e,color:#fff,stroke:#2575fc
    style H fill:#1a1a2e,color:#fff,stroke:#2575fc
```

That's my graduation project: a real-time voice + face emotion analyzer. The speech side became a paper I'm now pushing toward a Q1/Q2 journal.

---

## 📈 My "training log"

| Epoch | What I did | Loss ↓ / Skill ↑ |
|:--:|---|---|
| 1 | Handwritten Arabic digit recognition | CNNs unlocked |
| 2 | Text-to-video retrieval | Embeddings unlocked |
| 3 | Multimodal country + weather classification (100+ students' data) | Fusion unlocked |
| 4 | Pipelined RISC CPU in SystemVerilog | Hardware brain unlocked |
| 5 | BMU verification environment | Bug-hunting unlocked |
| 6 | Real-time emotion analyzer + SER paper | Research mode unlocked |
| ⏳ | Arabic LLM critical-thinking benchmark | *training...* |

---

## 🕹️ Pick a branch

<details>
<summary><b>🤖 I want to talk AI/ML</b></summary>

Speech emotion recognition, multimodal learning, Arabic NLP, LLM benchmarking. Bring a dataset and a bad idea and I'm in.
</details>

<details>
<summary><b>🔧 I want to talk hardware</b></summary>

Pipelines, hazards, predication, UVM-style verification, and why the bug is always in the testbench until it isn't.
</details>

<details>
<summary><b>🐧 I want to learn Linux or Verilog</b></summary>

I'm an authorized Linux instructor at Birzeit and a volunteer Verilog tutor. Ask me anything.
</details>


---

## 🛠️ Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,opencv,jupyter,cpp,linux,bash,java,spring,git&theme=dark" /><br/>
<img src="https://img.shields.io/badge/SystemVerilog-1a1a2e?style=for-the-badge" />
<img src="https://img.shields.io/badge/UVM-1a1a2e?style=for-the-badge" />
<img src="https://img.shields.io/badge/Verilog-1a1a2e?style=for-the-badge" />

</div>

---

## 🐍 Contribution snake

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/itsAsmaa/itsAsmaa/output/github-snake-dark.svg" />
  <img alt="snake" src="https://raw.githubusercontent.com/itsAsmaa/itsAsmaa/output/github-snake.svg" />
</picture>
</div>

---

## 📊 Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=itsAsmaa&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f0c29&title_color=2575fc&icon_color=6a11cb" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=itsAsmaa&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f0c29&title_color=2575fc" />

</div>

---

<div align="center">

### `$display("Let's build something. Reach me below.");`

<a href="https://itsasmaa.github.io/Asmaa-Fares-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-6a11cb?style=for-the-badge&logo=githubpages&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/asmaafares/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:2575fc,50:6a11cb,100:0f0c29&section=footer" width="100%" />

</div>
