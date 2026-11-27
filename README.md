<p align="center"><img src="03_app/public/favicon.svg" width="88" height="88" alt="The logo: four material swatches on a dark tile, one in the app's orange"></p>

<h1 align="center">Material Finder</h1>

<p align="center">
Team 7: building materials in photos<br>
Ugo, Alvaro, Sneha<br>
AI Methods I, hackathon, IAAC MaAI 2026/27 (16 to 20 November 2026)
</p>

<p align="center">
<a href="01_autoencoder/"><img alt="Trained with PyTorch" src="https://img.shields.io/badge/trained_with-PyTorch-1b2129?style=flat-square&logo=pytorch&logoColor=white"></a>
<a href="https://huggingface.co/iaac-maai/hackathon-team7-material-finder-ae"><img alt="Model on Hugging Face" src="https://img.shields.io/badge/model-Hugging_Face-1b2129?style=flat-square&logo=huggingface&logoColor=white"></a>
<a href="02_model_server/"><img alt="Served with ONNX Runtime" src="https://img.shields.io/badge/served_with-ONNX_Runtime-1b2129?style=flat-square&logo=onnx&logoColor=white"></a>
<a href="https://team7-material-finder.onrender.com"><img alt="Gradio server on Render" src="https://img.shields.io/badge/server-Gradio_on_Render-1b2129?style=flat-square&logo=render&logoColor=white"></a>
<a href="03_app/"><img alt="App on Cloudflare Pages with D1 and R2" src="https://img.shields.io/badge/app-Cloudflare_Pages-1b2129?style=flat-square&logo=cloudflarepages&logoColor=white"></a>
<a href="03_app/public/cloud.js"><img alt="Point cloud in three.js" src="https://img.shields.io/badge/point_cloud-three.js-1b2129?style=flat-square&logo=threedotjs&logoColor=white"></a>
</p>

An interior designer or architect sees a surface they like (a floor, a wall, a facade) and wants to know *what material is this, and what looks like it?* Upload a photo, and Material Finder answers with the material, five clean CC0 swatches you can use in a render, and five similar real photos out of MINC-2500. Save the best ones to a mood board for your client.

**[Open the app](https://team7-material-finder.pages.dev)** (password in the course hand-in) · [model server](https://team7-material-finder.onrender.com) · [model on Hugging Face](https://huggingface.co/iaac-maai/hackathon-team7-material-finder-ae)

![The Home page: all 5,180 photos and swatches as dots in 3D, where the v3 model puts them. The cloud turns, then is coloured by the 13 clusters the model found without labels, by the true material, and by the disagreements between the two, then zooms in](docs/images/cloud_tour.gif)

## The idea

The Home page is the model's map. Every one of the 5,180 photos and swatches is one dot, placed where model v3 puts it: its code of 32 numbers squashed to 3D with UMAP. Images with similar codes sit close together, so finding a material for your photo means finding the closest dots.

The colours in the animation are the three views of the same map. **Clusters:** k-means on the codes, without labels, finds 13 groups; each is 88 to 97% one material, and 93% of the photos sit in their own material's cluster. **True material:** the labels from the dataset, which mostly match the clusters. **Disagreements:** only the photos that landed in another material's cluster stay bright, so you can see where the model gets it wrong. The map is made once, offline, by [`cloud_layout.py`](01_autoencoder/scripts/cloud_layout.py).

## The model

![The network: a photo goes through frozen DINOv2, our feature autoencoder squeezes it to 32 numbers, and those numbers find the nearest swatches and photos](01_autoencoder/notebook/20_architectures.png)

We kept the autoencoder from Monday but changed what goes into it. The four designs we tried, from top to bottom: pixel autoencoders (A, B), then a frozen network that describes texture with an autoencoder on top (C, D). The app runs the last design, with one change in training (v3, below).

```mermaid
flowchart LR
    A["Photo<br/>centre crop, 224 × 224"] --> B["DINOv2-small<br/>frozen, 22 M"]
    B --> C["768 features"]
    C --> D["Encoder<br/>768 → 256 → 32"]
    D --> E(["Code: 32 numbers"])
    E --> F["Decoder<br/>32 → 256 → 768"]
    F --> G["Rebuild error<br/>→ 'unusual' hint"]
    E --> H["5 nearest CC0 swatches<br/>out of 1,280"]
    E --> I["5 nearest MINC photos<br/>out of 3,900 → material vote"]
    classDef code fill:#fbe7dc,stroke:#e8703f,color:#3d1a0a
    classDef part fill:#ffffff,stroke:#1b2129,color:#1b2129
    class E code
    class A,B,C,D,F,G,H,I part
```

| Network | Reads | Learns | Why we changed | Top-1 | precision@5 | Unusual AUC |
|---|---|---|---|---:|---:|---:|
| v1 | 64 px pixels, conv AE | to redraw the pixels | the best of three Monday setups (dense, conv 32, conv 128) | n/a | 0.14 | 0.65 |
| v2 | frozen DINOv2 on the centre crop, feature AE | to rebuild the 768 features | v1 put photos of the same colour together, whatever the material | 0.698 | 0.607 | 0.818 |
| **v3 (live)** | the same as v2 | rebuild + 0.3 × supervised contrastive loss | in v2, look-alike materials still shared neighbours | **0.798** | **0.768** | **0.829** |

precision@5 = share of the 5 nearest gallery photos with the right material (random: 0.077). v2 and v3 are measured with the ONNX file on the 3,250 test photos against the app's 3,900-photo gallery. The setup of v3 was chosen on the validation set, over 3 seeds, in [`supervised_ae_final.ipynb`](01_autoencoder/notebook/supervised_ae_final.ipynb); the deployed model is made by [`export_material_finder_v3_final.ipynb`](01_autoencoder/notebook/export_material_finder_v3_final.ipynb).

![Training curves of v2, rebuild + CE and v3 over 30 epochs](01_autoencoder/figures/29_v3_training_curves.png)

Training curves of the deployed setup (orange). Adding the label loss costs a little rebuild error against rebuild-only v2 (grey), but the rebuild still goes down to the end, so the code still describes the photo and not only its label.

![Every setup we measured, by precision@5](01_autoencoder/notebook/21_model_comparison.png)

Every setup we measured. Monday's pixel autoencoders (blue, brown) barely beat a random guess, and a bigger one wasn't better (panel c). What goes in made the difference: ResNet-18 features lifted precision@5 to 0.47, DINOv2 on the centre crop to 0.65, and the supervised loss of v3 to 0.77 on the app gallery.

![Per-material top-1 for v2 and v3, and what v3 confuses](01_autoencoder/notebook/25_supervised_ae_per_material.png)

Where it works and where it fails. Every material improved from v2 to v3, metal, wood and tile the most. Carpet, wallpaper and brick are easy (0.87 and up); metal (0.67), mirror (0.71), painted and wood (0.73) are the weak spots. The confusion matrix shows why: mirror is taken for glass or a painted wall, glass for mirror, brick and stone for each other. In a small centre crop they really do look alike, and a mirror shows whatever it reflects. The details and the limitations are in [`01_autoencoder/`](01_autoencoder/).

## The app

![A tour of the app: home, browse, upload a photo, its matches and more like this](docs/images/app_tour.gif)

You upload a photo of a surface. The model answers with a material and the share of the 5 most similar photos that agree, then the five clean swatches and the five photos that decided the answer. Every swatch and photo opens in a pin view with its licence, **Save** to a mood board, and **More like this**.

| | |
|---|---|
| ![Browse: the library filtered to brick](docs/images/02_browse.jpg) | ![Upload: the model answers Brick 100%](docs/images/03_upload_result.jpg) |
| **Browse.** All 5,180 samples on one canvas, filtered by material, swatch or photo, colour, or a search like "oak" or "terrazzo". Here: brick, clean swatches and real photos together. | **Upload.** The answer is a vote of the 5 nearest photos, not a probability. Only the middle of the photo is used, and the page says so. |
| ![Matches: five CC0 swatches and five MINC photos](docs/images/04_upload_matches.jpg) | ![More like this: a cobblestone swatch on a sphere and its neighbours](docs/images/05_more_like_this.jpg) |
| **Matches.** Five clean CC0 swatches, free to use in a render, then the five real photos that decided the answer, so you can check why it said brick. | **More like this.** A swatch on a sphere with its source and licence, and the same nearest-neighbour search started from it. |

![The sample ring](docs/images/01_home.jpg)

The first Home page, a turning ring of samples, is still at `/ring`; the point cloud took its place at the end of the week.

## How it works

```mermaid
flowchart LR
    U["Designer<br/>uploads a photo"] --> W["Pages Functions on Cloudflare<br/>team password, predict,<br/>boards, history, activity log"]
    W -->|"/predict<br/>/similar"| S["Model server on Render<br/>Gradio + ONNX Runtime, v3"]
    S --> W
    W --> D[("D1<br/>searches, mood boards,<br/>activity events")]
    W --> R[("R2<br/>the uploaded photos")]
    H["Hugging Face<br/>model, gallery, thumbnails"] -.-> S
    H -.-> U
    classDef you fill:#fbe7dc,stroke:#e8703f,color:#3d1a0a
    classDef part fill:#ffffff,stroke:#1b2129,color:#1b2129
    classDef store fill:#f4f5f6,stroke:#1b2129,color:#1b2129
    class U you
    class W,S part
    class D,R,H store
```

The page never talks to the model. The middleware ([`_middleware.js`](03_app/functions/_middleware.js)) checks the team password on every request; [`predict.js`](03_app/functions/api/predict.js) asks the server on Render, and only stores the photo in R2 and the search in D1 once the model has answered, so a sleeping server leaves nothing half-saved. The activity log is written after the answer is sent. The free server sleeps after 15 minutes; the Upload page wakes it up when it opens. The details are in [`03_app/`](03_app/) and [`02_model_server/`](02_model_server/).

The final hand-in is in [`04_final/`](04_final/): the [system](04_final/diagrams/system.png), [user-flow](04_final/diagrams/user_flow.png) and [sequence](04_final/diagrams/sequence.png) diagrams of the final app, our three statements, the limitations and the [proofs](04_final/PROOFS.md).

## Live parts

| Part | Link | Day |
|---|---|---|
| Model on Hugging Face (v3 = revision `cbe7297`) | https://huggingface.co/iaac-maai/hackathon-team7-material-finder-ae | Monday (v1), v3 later in the week |
| Model server (Render) | https://team7-material-finder.onrender.com | Tuesday |
| App (Cloudflare Pages, password protected) | https://team7-material-finder.pages.dev | Wednesday |
| Admin activity dashboard, point cloud Home, How it works | the same app | Thursday and Friday |

The app password is in the course hand-in, not in this repository. The model server needs about a minute to wake up.

## Repository

| Folder | What's in it |
|---|---|
| [`01_autoencoder/`](01_autoencoder/) | Monday: the dataset, the notebook with three setups, similarity search, the unusual score, the ONNX model, the model card and the slides. Then the improvement rounds (ResNet-18 and DINOv2 features, centre crop), the supervised autoencoder and the export of v3, the model the app runs |
| [`02_model_server/`](02_model_server/) | Tuesday: the model server (Gradio and ONNX Runtime on Render), its tests, an API example and `call_api.ipynb` |
| [`03_app/`](03_app/) | Wednesday: the app on Cloudflare Pages, with Functions, D1 for searches and boards and R2 for the photos; user stories and diagrams in `03_app/diagrams/`. Thursday and Friday: the admin activity dashboard, the point cloud Home and How it works |
| [`04_final/`](04_final/) | Thursday: the README of the final app with our three statements and the limitations, the system, user-flow and sequence diagrams, and the proofs |
| [`docs/images/`](docs/images/) | The images of this README: the point cloud animation, the app tour and five screens |

## Dataset

[MINC-2500](https://huggingface.co/datasets/mcimpoi/minc-2500_split_1) (Materials in Context), Bell et al., CVPR 2015, CC BY 4.0. We use the 13 building materials (brick, carpet, ceramic, glass, metal, mirror, painted, plastic, polished stone, stone, tile, wallpaper, wood): 27,625 train, 1,625 validation and 3,250 test patches. The clean swatches are CC0, from ambientCG and Poly Haven via MatSynth. The data isn't in this repository.

## AI usage

| | |
|---|---|
| Tools | Claude Code and ChatGPT |
| Why | We used AI to accelerate development in areas where we had limited experience or had not written the code before. It was useful when trying out new ideas, solving technical problems, running experiments and checking our code. This included ONNX export, Gradio, Cloudflare Functions, and D1/R2 integration |
| Where | **Monday:** notebook structure, ONNX export, model card. The improvement experiments (ResNet-18 and DINOv2 features, centre crop, supervised contrastive loss), their notebooks and figures. **Tuesday:** While working on the model server, tests, API notebook and Cloudflare application. **Wednesday:** To organise the user stories, diagrams and application design. **Thursday:** When working on the login system, admin dashboard, final diagrams, `PROOFS.md`, README files and final report. **After the review:** this README's layout and texts, the point cloud animation (recorded from the app's own Home page) and the cleanup of the repository |
| How | We provided the AI agent with our goals, user requirements, preferred style, and technical questions. We asked for one working step at a time, then reviewed and tested the suggested changes ourselves. We checked notebook outputs, verified experimental results, and ran tests to confirm that the implementation worked. We manually entered all passwords and tokens in the terminal; the AI agent never had access to them. We also reviewed and modified AI-generated content rather than accepting everything automatically |

Lessons learned: AI helped us work faster, explore unfamiliar technologies, and generate ideas during development. However, its suggestions were not always correct and required careful verification. Running experiments and reviewing outputs took additional time, so we learned that generating code quickly does not necessarily mean completing work quickly. We also experienced a merge conflict in the Monday notebook that went unnoticed, teaching us the importance of reviewing changes and checking the final version of shared files. Overall, AI was most useful as a development assistant, but the final decisions, testing, and responsibility remained with the team.

**We can explain every part.** The three statements in [`04_final/README.md`](04_final/README.md) are written by the team.

## Licence

MIT for the code, see [LICENSE](LICENSE). MINC-2500 is CC BY 4.0 (Bell et al., 2015). The swatches are CC0 (ambientCG, Poly Haven).
