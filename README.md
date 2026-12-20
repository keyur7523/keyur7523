# Keyur Pawaskar

I'm a software engineer based in Fresno, California. I work on applied AI, machine learning, and the software that makes these systems useful in practice.

Currently, I'm the sole developer of an AI-assisted documentation platform at a cardiovascular clinic. Outside of work, I spend a fair amount of time implementing machine learning algorithms from scratch, reading about how they work, and running small experiments to see where they break.

Previously, I worked on data processing and automation at YouGov. I have a master's in Computer Science from California State University, Fresno, where I also worked as a graduate research assistant.

[Website](https://keyur-portfolio-psi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/keyur-pawaskar/) · [X](https://x.com/keyur_pawa13430)

## What I'm working on

At the clinic, I built HAVA, a system that helps doctors dictate and edit clinical notes, review transcription errors, and process incoming medical documents. Four providers and four scribes use it across roughly 60 patient notes a day.

A few things I've worked on there:

- Live speech recognition and voice editing inside an existing electronic health record system, integrated through a Chrome extension without access to an API.
- A transcription review system that compares two transcriptions of the same recording and checks medication names against patient records and a vocabulary of over 12,000 medications.
- A document processing pipeline that runs vision-language models on a local GPU. Of 2,146 incoming scans, approximately 87% were filed automatically.
- A workflow that tracks clinical notes from dictation through signature, with staff assignments, deadlines, and reminders.

One interesting problem was figuring out where one document ends and the next begins in a batch of scanned medical forms. A model would occasionally read the same handwritten name differently on consecutive pages, splitting a single document into two. Using the structure and sequence of the forms turned out to be a more reliable way to group them.

A lot of my work involves problems like this.

## Selected projects

### [Catalog Search](https://github.com/keyur7523/catalog_search_mcp)

An experiment in search relevance over 43,000 product listings from Wayfair.

I started with vector search, then added keyword search (BM25), reciprocal rank fusion, and a cross-encoder for reranking.

On 379 human-labeled queries, the percentage of searches returning an exact match in the top 10 went from 77.0% to 87.6%. Reranking twice as many candidates improved that to 87.9%, so I kept the smaller configuration as the default.

The search engine is also available as an MCP server.

### [Chest X-Ray Classification](https://github.com/keyur7523/chest-xray-pneumonia)

A study of how much pretraining helps when working with a relatively small medical imaging dataset.

I trained and compared four models on pediatric chest X-rays, ranging from a small convolutional network to a fine-tuned ResNet-18. I also implemented Grad-CAM to investigate what parts of the images influenced the predictions.

The fine-tuned model achieved a test ROC-AUC of 0.970. It identified all 390 pneumonia cases, but also incorrectly flagged 94 of the 234 normal images.

The most interesting part of this project was understanding why performance changed so much between the validation and test sets.

### [Northwind Support Agent](https://github.com/keyur7523/rag-assistant)

A customer support agent that can look up orders, search company policies, calculate return deadlines, and draft replies for human review.

I built an evaluation suite with 18 test cases that checks two things independently:

- Did the agent use the right tools?
- Did it arrive at the right answer?

An agent can correctly guess the status of an order without ever looking it up. I wanted the evaluation to catch that.

### [ProbeKit](https://github.com/keyur7523/probekit)

A toolkit for running experiments across language models, comparing prompts, and evaluating the resulting outputs.

One experiment involved checking an LLM-based hallucination evaluator against 80 human-labeled examples. The original evaluator caught 7 of 19 hallucinations. After a few changes, it caught all 19, although false positives increased from 9 to 12.

Both versions were evaluated on the same examples used to investigate the errors. A fresh set of examples would give a better estimate of how well the changes generalize.

### [Koda](https://github.com/keyur7523/koda)

A coding agent that explores a repository, plans changes, and proposes edits across files.

I was particularly interested in how much visibility a developer should have into what an agent is doing. Koda streams tool calls to the interface and presents proposed changes as a diff for review before writing them to disk.

Built with Python, FastAPI, React, TypeScript, and WebSockets.

## Learning machine learning from the ground up

I maintain a collection of [implementations and notebooks](https://github.com/keyur7523/deeplearning) where I work through machine learning concepts by building them.

I started with linear regression and gradient descent in NumPy, then moved on to neural networks, backpropagation, decision trees, language models, and convolutional networks.

I like implementing something by hand first, comparing it with a library implementation, and understanding where the differences come from.

A recent example is [Disaster Tweets](https://github.com/keyur7523/disaster-tweets), where I compared logistic regression against a small neural network for text classification. On the validation set, the simpler model was just as competitive.

## Other things I've built

- [Delegate](https://github.com/keyur7523/delegate) — An authorization layer that lets users control what an AI agent can do with their Gmail and Calendar.
- [AuthZ](https://github.com/keyur7523/authz) — A backend service for role-based and policy-based access control.
- [PromptLab](https://github.com/keyur7523/promptLab) — A workspace for comparing prompts across language models, tracking cost, latency, and responses.

## Tools I use

- **Languages** — Python, TypeScript, JavaScript, SQL
- **Machine learning** — PyTorch, NumPy, scikit-learn, pandas, Hugging Face
- **AI systems** — LangChain, LangGraph, vLLM, NVIDIA Riva, MCP
- **Backend** — FastAPI, Flask, PostgreSQL, MongoDB, Redis
- **Frontend** — React, Next.js, Chrome Extensions
- **Infrastructure** — Docker, AWS, GitHub Actions, Linux

## Currently interested in

Information retrieval, language model evaluation, deep learning, and building reliable AI systems for real-world applications.

I'm also open to software engineering, applied AI, and machine learning opportunities in the US.
