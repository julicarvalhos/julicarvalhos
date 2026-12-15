# Juliana Carvalho

Computer Science student at **UTFPR Campo Mourão**, Brazil (expected December 2028). I work on machine learning for audio and build the full-stack tools around it: experiment tracking, APIs and web apps.

**Looking for an internship in machine learning, data or Python back-end from July 2027** (remote or hybrid).

**Python · SQL · TypeScript · Go · React · FastAPI · Flask · PostgreSQL · scikit-learn · PyTorch · pandas · Docker · Git**

## Projects

### Bird Vocalization Detection
Undergraduate research advised by Prof. Juliano Foleiss. I build Python pipelines that detect bird songs in field recordings, moving step by step from energy thresholds to SVMs, hidden Markov models and pretrained neural network embeddings. Evaluation uses stratified cross-validation, data-leakage control and ablation studies, with experiments on a remote Linux server. Paper in preparation.

`Python` `scikit-learn` `SciPy` `librosa` `Hidden Markov models` `Linux`

### [Detecting AI-Generated Music](https://github.com/julicarvalhos/deteccao-musica-ia)
A research proposal on whether one-class detectors trained only on real music generalize to unseen generators (Suno, Udio). I built a leave-one-generator-out protocol with artist-level splits, AUC, EER and DeLong tests. The key finding: a dataset bias (a ~7.1 kHz frequency cutoff present only in generated songs) made a binary classifier look near-perfect; once removed, AUC fell from 0.99 to 0.59 across generators from different companies.

`Python` `PyTorch` `scikit-learn` `librosa` `LaTeX`

### [NextWatch](https://github.com/julicarvalhos/NextWatch)
Movie recommendations based on your watch history. Each watched film "votes" for the films TMDB recommends for it; the engine counts the votes, skips films already seen or with too few ratings, and ranks the rest. Requests run in parallel, so a history of 30+ films is processed in about 2 seconds. Tested with pytest and GitHub Actions; v1.0 released in December 2026.

`Python` `Flask` `JavaScript` `REST APIs` `pytest` `GitHub Actions`

### Experiment Tracker
A tool to log and compare machine learning experiments from any research project. A Python library records every run (parameters, code version, metrics and predictions), and a web app compares configurations side by side. Already in use in my research, where it reproduced earlier results exactly.

`Python` `pandas` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker` `GitHub Actions`

### [Amplify](https://github.com/izabartolini/amplify)
A social network where amateur musicians find each other, share their work and organize events, built by a team of four. I was the top contributor (64 of 139 commits), working across the whole stack: Go endpoints for posts, likes, comments, follows, events and notifications (Observer pattern), the React screens that use them, and a fix for sensitive data exposed in the feed.

`Go` `Gin` `PostgreSQL` `React` `JavaScript`

## Languages

Portuguese (native) · English (fluent, IELTS Academic 8.0) · French (B2) · Spanish and German (basic)

## Contact

[LinkedIn](https://www.linkedin.com/in/julicarvalhos) · julicarvalho4800@gmail.com
