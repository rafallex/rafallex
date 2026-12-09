# Hi, I'm Rafael

M.Sc. student in **Image Analysis and Machine Learning** at Uppsala University (Sep 2024 – Jun 2027), after a B.Sc. in **Data Science** from NOVA IMS (Lisbon) and an Erasmus semester at Lund University. I work on **computer vision and deep learning**. Portuguese, based in Stockholm.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rafael--alexandre--proenca-0A66C2?style=flat)](https://linkedin.com/in/rafael-alexandre-proenca)
[![Website](https://img.shields.io/badge/Website-rafallex.github.io-222222?style=flat)](https://rafallex.github.io/)

## Research

- **M.Sc. thesis at AI Sweden**, Gothenburg, hybrid (Jan – Jun 2027). *Closing the Loop: Health-Driven Frame Selection for Self-Supervised Driving Video.* Cars record more camera frames than they can store, so a self-supervised model that keeps learning from them has to choose which frames to keep. The thesis asks whether label-free health signals from the model can steer that choice, and whether the loop stays stable, on BDD100K. It is part of AI Sweden's project [Continuous, Active Federated Learning for Data Streams](https://aidotse.github.io/cafl4ds/).
- **Research intern at Furhat Robotics**, Stockholm (Jun – Dec 2026). I worked on estimating attention and engagement from the robot's egocentric multimodal recordings, from data collection and annotation to model training, and built annotation tooling around a BoT-SORT-ReID / YOLOX tracking pipeline.

## Selected projects

- **[Multimodal cancer-cell classification](https://github.com/rafallex/multimodal-microscopy-distillation)**: malignant vs. benign oral cells from paired brightfield and fluorescence microscopy, in a Kaggle competition where test patients never appear in training. A dual-branch EfficientNet-B0 with AdaBN, then hard pseudo-labels and soft-target distillation on the unlabelled test cells, raised public AUC from **0.7455 to 0.8236** (mean of three seeds). The repo logs every version, including the ones that failed.
- **[Emotion-aware Furhat tutor](https://github.com/rafallex/furhat-emotion-tutor)** (group project): a Furhat robot tutor that adapts to the student's facial expression. My part was the vision side. I fine-tuned a ViT-Base on four-class RAF-DB, where training the head first and then the full network raised test accuracy from **0.76 to 0.96**, and built the FastAPI service that feeds the emotion to the robot's dialogue.
- **[Furhat wellbeing check-ins](https://github.com/rafallex/HRI_Furhat)** (group HRI study): do students perceive an empathetic robot differently from a neutral one? A between-subjects study with 23 students, using the RoPE and Godspeed scales. I worked on the design, the analysis and the report, and added a Gemini backend.
- **[Football pass-danger model](https://github.com/rafallex/football-pass-danger-model)**: gradient boosting on StatsBomb event data that scores each pass by the chance of a shot within ten seconds, used to rank passers in five leagues.
- **[Time-to-detection of antibiotic effect](https://github.com/rafallex/bacterial-growth-detection)**: Gaussian processes, changepoint detection, bootstrap, HMMs and functional data analysis, compared on how early antibiotic-treated bacteria can be told apart from untreated ones in microfluidic time-lapse data.
- **Radiology reference-segmentation tool** (team project, ongoing): a 3D Slicer module where users run the team's segmentation models and correct the proposals. My part is the front end (private repository).

## Other projects

<details>
<summary>Course and side projects</summary>

- **[Aang on Furhat](https://github.com/rafallex/aang-furhat)**: a talking Aang character driven live from Python over the Furhat Realtime API, with hands-free LLM conversation, a custom face and an "Avatar State" it triggers on its own.
- **[Jules on Furhat: a content-safety red team](https://github.com/rafallex/jules-furhat-redteam)**: a "no profanity" persona filters what the model writes but not text it fetches. The fix is a server-side proxy that cleans fetched text first.
- **[Neural networks from NumPy to PyTorch](https://github.com/rafallex/mnist-from-scratch-to-resnet)**: hand-written backprop in NumPy, then PyTorch up to a residual CNN on MNIST.
- **[Classical image analysis in MATLAB](https://github.com/rafallex/classical-image-analysis)**: thresholding, histogram flattening, Landsat composites, and rigid and SIFT-based image registration.
- **[Markov processes, checked by simulation](https://github.com/rafallex/markov-processes-simulations)**: mixing times, Pólya recurrence, and the secretary problem as an absorbing Markov chain.
- **[LLM trustworthiness evaluation](https://github.com/rafallex/llm-trustworthiness-eval)**: gemma-2b-it on DecodingTrust prompts. A debiasing prompt lowered fairness accuracy from 59% to 50% because the model started answering "yes" to everything.
- **[Mushroom-ID chatbot](https://github.com/rafallex/mushroom-id-chatbot)**: photo and text in, a strict-JSON description and answers out, with a guard that refuses foraging advice.
- **[Greek mythology chatbot](https://github.com/rafallex/greek-mythology-chatbot)** (team of three): LoRA fine-tuning of Qwen3-0.6B, compared side by side with the base model in Gradio.
- **[Credit data lookup service](https://github.com/rafallex/credit-data-lookup-service)**: a Node/Express service that merges three upstream APIs, with SQLite caching and Jest tests.

</details>

## Tools

Python, PyTorch, timm, Hugging Face, scikit-learn, OpenCV, NumPy/SciPy/Pandas, MATLAB, R, FastAPI, SQL, Git, 3D Slicer
