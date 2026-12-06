# Hi, I'm Rafael

M.Sc. student in **Image Analysis and Machine Learning** at Uppsala University (Sep 2024 – Jun 2027), building on a B.Sc. in **Data Science** from NOVA IMS (Lisbon) and an Erasmus semester at Lund University. I work on **computer vision and deep learning**. Portuguese, based in Stockholm.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rafael--alexandre--proenca-0A66C2?style=flat)](https://linkedin.com/in/rafael-alexandre-proenca)
[![Website](https://img.shields.io/badge/Website-rafallex.github.io-222222?style=flat)](https://rafallex.github.io/)
[![Email](https://img.shields.io/badge/Email-rafaeltproenca%40gmail.com-555555?style=flat&logo=gmail&logoColor=white)](mailto:rafaeltproenca@gmail.com)

## Research

- **Research intern at Furhat Robotics**, Stockholm (Jun – Dec 2026). I work on attention and engagement estimation from the robot's egocentric multimodal recordings, from data collection and annotation to model training, and built annotation tooling around a BoT-SORT-ReID / YOLOX tracking pipeline.
- **M.Sc. thesis at AI Sweden**, Gothenburg, hybrid (Jan – Jun 2027). *Closing the Loop: Health-Driven Frame Selection for Self-Supervised Driving Video.* Cars record more camera frames than they can store, so a self-supervised model that keeps learning from them has to choose which frames to keep. The thesis asks whether label-free health signals from the model can steer that choice, and whether the loop stays stable, on BDD100K driving video. It is part of AI Sweden's project [Continuous, Active Federated Learning for Data Streams](https://aidotse.github.io/cafl4ds/).

## Selected projects

- **[Multimodal cancer-cell classification](https://github.com/rafallex/multimodal-microscopy-distillation)** — course project (1MD042). Classifying oral cells as malignant or benign from paired brightfield and fluorescence microscopy, in a Kaggle competition where the test patients never appear in training. I used a dual-branch EfficientNet-B0 with AdaBN. What worked best was adding the unlabelled test cells to training, first as hard pseudo-labels and then as soft targets from a teacher model. The repo has a LaTeX write-up and a log of every version, including the ones that did not work.
- **[Emotion-aware Furhat tutor](https://github.com/rafallex/furhat-emotion-tutor)** — group project (1MD032). A Furhat robot acts as a study tutor and adapts its tone and gestures to the student's facial expression. My part was the vision side. I fine-tuned a ViT-Base on RAF-DB for four emotion classes, first training only the classification head and then the whole network, and built the FastAPI service that connects the emotion model to the robot's Gemini dialogue.
- **[Furhat robot for student wellbeing check-ins](https://github.com/rafallex/HRI_Furhat)** — group HRI study (1MD043). We tested whether students perceive an empathetic robot differently from a neutral one during a short wellbeing check-in (between-subjects, 23 students, RoPE and Godspeed scales). I helped with the experimental design, the analysis and the report, and added a Gemini backend to the robot's dialogue system.
- **Radiology reference-segmentation tool** — team project (1MD036, ongoing) for the Radiological Image Analysis group at Uppsala University. I'm building the front end, a 3D Slicer module where users load images, run the project's segmentation models and correct the proposals. It talks to the team's FastAPI backend (private team repository).

## Other course projects

- **[Time-to-detection of antibiotic effect](https://github.com/rafallex/bacterial-growth-detection)** (1MD048) — compared Gaussian processes, changepoint detection, bootstrap, hidden Markov models and functional data analysis for how soon antibiotic-treated bacteria can be told apart from untreated ones in microfluidic time-lapse data.
- **[Markov processes, checked by simulation](https://github.com/rafallex/markov-processes-simulations)** (1MS012) — notebooks comparing simulations with theory for the mixing time of a card shuffle and Pólya recurrence of random walks, plus a group report on the secretary problem as an absorbing Markov chain.
- **[Football pass-danger model](https://github.com/rafallex/football-pass-danger-model)** (1RT001) — a gradient-boosting model on StatsBomb event data that scores whether a pass is followed by a shot within ten seconds, used to rank passers in five leagues.
- **[Neural networks from NumPy to PyTorch](https://github.com/rafallex/mnist-from-scratch-to-resnet)** (1RT720) — a fully connected network in NumPy with backprop written by hand, then PyTorch models up to a residual CNN, on MNIST.
- **[Classical image analysis in MATLAB](https://github.com/rafallex/classical-image-analysis)** (1MD110) — histogram flattening and Otsu and iterative thresholding written by hand, colour segmentation, a Landsat false-colour composite, and image registration (rigid intensity-based and SIFT feature-based).
- **[Mushroom-ID chatbot](https://github.com/rafallex/mushroom-id-chatbot)** (1RT730) — a multimodal chatbot that takes a mushroom photo, extracts a strict-JSON description of its visible features and answers follow-up questions, while refusing foraging and edibility advice. It runs on Gemini, or on Llama 3.1 with BLIP image captions through Hugging Face.
- **[LLM trustworthiness evaluation](https://github.com/rafallex/llm-trustworthiness-eval)** (1RT730) — tested gemma-2b-it for fairness, stereotype agreement and toxicity on DecodingTrust prompts. A debiasing prompt lowered accuracy on the fairness task from 59% to 50%, because the model then answered "yes" to every prompt.
- **[Greek mythology chatbot](https://github.com/rafallex/greek-mythology-chatbot)** (1RT730, team of three) — LoRA fine-tuning of Qwen3-0.6B on scraped Theoi and Wikipedia articles, with off-topic examples mixed in to limit forgetting, and a Gradio UI that compares the base and fine-tuned models side by side.

## Side projects

- **[Aang on Furhat](https://github.com/rafallex/aang-furhat)** — a talking Aang character on a Furhat robot, driven live from Python over the Realtime API. It holds hands-free conversations through an LLM, wears a custom face, and enters the "Avatar State" on its own when the conversation turns serious: a face swap, LED glow, head rise and a pitched-down voice.
- **[Jules on Furhat: a content-safety red team](https://github.com/rafallex/jules-furhat-redteam)** — a Pulp Fiction character built in Furhat AI Creator. A "no profanity" persona controls what the model writes but not what it quotes, so text fetched through an action was spoken unfiltered. The fix is a server-side proxy that cleans fetched text before the character receives it.
- **[Credit data lookup service](https://github.com/rafallex/credit-data-lookup-service)** — a backend take-home: a Node/Express service that calls three upstream endpoints in parallel, merges them into one response and caches it in SQLite, with Jest unit tests.

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white) ![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat) ![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

- **Deep learning & computer vision:** Vision Transformers, CNNs, transfer learning, knowledge distillation, semi-supervised learning, multi-object tracking (YOLOX, BoT-SORT-ReID)
- **Statistics:** Gaussian processes, hidden Markov models, changepoint detection, bootstrap, functional data analysis, Markov chains
- **Also:** SQL, Bash, timm, NumPy, SciPy, Pandas, scikit-image, 3D Slicer, Jupyter, Kaggle, Gemini API
