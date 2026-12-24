# Awesome French AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> The artificial intelligence ecosystem of France, from frontier labs and open-weight models to startups, research institutes, compute and the people building them.
>
> *L'écosystème de l'intelligence artificielle en France, des laboratoires de pointe aux startups, à la recherche et aux personnes qui le font avancer.*

France has become Europe's largest AI startup ecosystem — 1,100+ AI startups according to the [France Digitale × Sopra Steria 2026 mapping](https://francedigitale.org/publications/mapping-startups-ia-2026) — with frontier labs shipping open-weight models, and a research tradition that trained a large share of the field's current leaders. This list maps that ecosystem for builders, researchers, and anyone trying to understand who's who.

**Scope:** actors that build AI (labs, models, tools, AI-native companies) — not general tech companies that merely use it. One line per entry. Curated, not exhaustive.

## Contents

- [Labs & Frontier Models](#labs--frontier-models)
- [Open-Source Models & Libraries](#open-source-models--libraries)
- [AI-Native Startups](#ai-native-startups)
  - [Enterprise AI & Developer Tools](#enterprise-ai--developer-tools)
  - [Health & Life Sciences](#health--life-sciences)
  - [Vertical AI](#vertical-ai)
- [Research & Academia](#research--academia)
- [Infrastructure & Compute](#infrastructure--compute)
- [Investors](#investors)
- [Communities & Events](#communities--events)
- [People to Follow](#people-to-follow)
  - [Founders & Executives](#founders--executives)
  - [Researchers](#researchers)

## Labs & Frontier Models

- [Mistral AI](https://mistral.ai) - Paris-based frontier lab founded in 2023 by Arthur Mensch, Guillaume Lample, and Timothée Lacroix. Open-weight and proprietary models (Mistral Large 4, a ~1T-parameter open-weight MoE released October 2026; Medium/Small; Codestral; Pixtral; Voxtral; Mistral OCR) and Vibe, its work and coding agent (Le Chat was renamed Vibe in May 2026). Previewed Mistral Crash Dynamics ("Crashtral"), a physics model for vehicle crash simulation, in December 2026 (open weights planned for January 2027). Raised a €3B Series D at a €21B+ valuation in September 2026, led by Samsung. Europe's flagship AI lab.
- [Hugging Face](https://huggingface.co) - The "GitHub of machine learning," co-founded by French entrepreneurs Clément Delangue, Julien Chaumond, and Thomas Wolf. Hosts millions of models; the central hub of open-source AI. Nvidia agreed to acquire it for ~$12.9B in September 2026; closing expected in H1 2027, pending regulatory approval.
- [AMI Labs](https://amilabs.xyz) - Advanced Machine Intelligence, founded late 2025 by Yann LeCun after leaving Meta. Builds JEPA-based world models that learn from real-world sensory data, not text. CEO: Alexandre LeBrun. Raised a $1.03B seed at a $3.5B pre-money valuation (March 2026) — the largest seed in European history. HQ Paris, with hubs in New York, Montreal, and Singapore.
- [H Company](https://hcompany.ai) - Founded 2023 in Paris. Builds computer-use agents that operate software interfaces like a human (Runner H, Holo open-weight models up to Holo4, Holo Tab). Raised a $220M seed in 2024. CEO: Gautier Cloix (ex-Palantir France) since 2025.
- [Kyutai](https://kyutai.org) - Non-profit open-science lab backed by Xavier Niel, Rodolphe Saadé, and Eric Schmidt (€300M). Released Moshi, the first real-time full-duplex speech dialogue model, and Hibiki for simultaneous speech translation. 2026 releases include Pocket TTS (100M-parameter text-to-speech running in real time on CPU), Hibiki-Zero, and REKI (open-weight vision-language-action model for robotics).
- [Gradium](https://gradium.ai) - Kyutai spin-off founded in 2025 by Neil Zeghidour, Laurent Mazaré, Alexandre Défossez, and Olivier Teboul. Real-time, ultra-low-latency audio language models (speech-to-text, text-to-speech, voice cloning); a French alternative to ElevenLabs. Seed extended past $100M in 2026, with Nvidia joining.
- [Genesis AI](https://genesis.ai) - Physical AI lab founded in 2024 by Zhou Xian and Théophile Gervet (ex-Mistral), with offices in Paris and Silicon Valley. Builds a universal robotics foundation model (GENE-26.5) trained on simulation and human-hand data, and the Eno general-purpose robot. $500M Series A at a $3.5B valuation (November 2026), co-led by Premji Invest, Khosla Ventures, and Eclipse.
- [Bioptimus](https://www.bioptimus.com) - Paris lab building foundation models for biology: H-Optimus (pathology) and M-Optimus, a multimodal "world model" combining pathology, spatial transcriptomics, and genomics. $76M raised.
- [LightOn](https://lighton.ai) - Founded 2016. Enterprise on-prem generative AI (Paradigm platform). First European GenAI company to IPO (Euronext Growth Paris: ALTAI, 2024).
- [Pleias](https://pleias.fr) - French-German lab training fully open LLMs for document processing. Coordinated Common Corpus, the largest fully open multilingual pretraining dataset (~2T tokens).
- [Meta FAIR Paris](https://ai.meta.com/research/) - Meta's fundamental AI research lab in Paris, opened in 2015. Much of the original LLaMA work, the DINO self-supervised vision models, and the Faiss similarity-search library were developed there; a key talent source for Mistral AI and Kyutai.

## Open-Source Models & Libraries

- [Mistral models](https://huggingface.co/mistralai) - Open-weight family (Mistral 7B, Mixtral, Pixtral, Mistral Large 4, and others), mostly under Apache 2.0, with some models under Mistral's research or non-production licenses. Among the most downloaded open LLMs worldwide.
- [Moshi](https://github.com/kyutai-labs/moshi) - Kyutai's speech-text foundation model and full-duplex dialogue framework, with the Mimi streaming neural audio codec. Apache / CC-BY.
- [Hibiki](https://github.com/kyutai-labs/hibiki) - Kyutai's model for simultaneous, on-device speech-to-speech translation.
- [Holo](https://huggingface.co/Hcompany) - H Company's open-weight computer-use models (Holo1, Holo1.5, Holo2, Holo3, Holo4) for agents that navigate GUIs. Holo4 (September 2026) ships as a 27B dense and a 35B-A3B MoE model; licenses differ by size.
- [H-Optimus](https://huggingface.co/bioptimus) - Bioptimus's 1.1B-parameter pathology foundation models, used by a majority of the top 20 pharma companies.
- [scikit-learn](https://scikit-learn.org) - The reference Python machine learning library, born at Inria and still largely maintained from France.
- [CamemBERT](https://camembert-model.fr) - The reference French language model (RoBERTa-based), from Inria's ALMAnaCH team. 4M+ downloads/month; CamemBERT 2.0 released to address concept drift.
- [PyLate](https://github.com/lightonai/pylate) - LightOn's library for training and serving ColBERT / late-interaction retrieval models, built on Sentence Transformers.
- [Common Corpus](https://huggingface.co/datasets/PleIAs/common_corpus) - Pleias's 2T+ token fully open, permissively licensed multilingual dataset for LLM pretraining.
- [ZML](https://github.com/zml/zml) - Paris-built open-source (Apache 2.0) inference stack on Zig, MLIR, and OpenXLA that runs LLMs on Nvidia, AMD, TPU, Trainium, and other accelerators from one codebase. The company raised ~$20M pre-seed + seed (2026).
- [pyannote.audio](https://github.com/pyannote/pyannote-audio) - The leading open-source speaker-diarization toolkit (45M+ monthly downloads in 2025), created by Hervé Bredin and now developed by pyannoteAI, which also releases the open Community-1 model. pyannoteAI raised an €8.1M seed led by Crane Venture Partners and Serena (2025).
- [ColPali & ViDoRe](https://huggingface.co/vidore) - ILLUIN Technology's open vision-language document retriever (ColPali) and the ViDoRe visual-document-retrieval benchmark. ICLR 2025 paper; a reference approach for OCR-free multimodal RAG.

## AI-Native Startups

### Enterprise AI & Developer Tools

- [Dust](https://dust.tt) - Founded 2022. Platform to build and govern enterprise AI agents connected to internal data and multiple LLMs. $40M Series B co-led by Sequoia and Abstract (2026).
- [Prisme.ai](https://www.prisme.ai) - Founded 2016 near Toulouse. Sovereign, open-source platform for building, deploying and governing AI agents; powers Bouygues Telecom's internal AI Studio (450+ agents), with clients including Orange, Air Liquide, Crédit Agricole and EDF.
- [Delos](https://delos.so) - Founded 2023 in Paris. Autonomous AI agents ("AI workers") that take on back-office roles in companies; customers include TotalEnergies and Icade. €10M Series A led by Bpifrance with C4 Ventures and Founders Future (2026).
- [Adaptive ML](https://www.adaptive-ml.com) - Founded 2023 by the team behind the Falcon open LLMs (ex-LightOn, Hugging Face). Reinforcement-learning platform to tune and operate open models for enterprise use. Paris and New York. Acquired by Datadog in June 2026; now part of Datadog AI Research.
- [Linkup](https://www.linkup.so) - Founded 2024. Web search API built for LLMs and AI agents, with licensed publisher content. $10M seed led by Gradient (2026).
- [Giskard](https://www.giskard.ai) - Founded 2021. Testing, red-teaming, and evaluation platform for LLM agents, including the open-source [giskard-oss](https://github.com/Giskard-AI/giskard-oss) library (Apache 2.0) for detecting hallucinations, prompt injection, and bias in LLMs, RAG systems, and agents. Created the Phare benchmark with Google DeepMind as research partner.
- [White Circle](https://whitecircle.ai) - Founded 2025. AI safety and control layer that supervises AI models and agents in production in real time; maintains the open-source Halo post-training framework. $60M Series A led by DST Global at a $500M valuation (2026).
- [Dataiku](https://www.dataiku.com) - Founded 2013 in Paris (now headquartered in New York, with major R&D in Paris). Enterprise platform for building, deploying, and governing ML models and AI agents. Valued at $3.7B (2022).
- [Probabl](https://probabl.ai) - Founded 2023. Inria spin-off led by scikit-learn's core maintainers that sustains scikit-learn and builds the open-source skore and skrub tabular-ML tools. €13M seed (2025).
- [Qevlar AI](https://www.qevlar.com) - Founded 2023. Agentic AI platform that autonomously investigates and correlates security alerts for security operations centers. $30M co-led by Partech and Forgepoint Capital (2026).
- [GetVocal](https://www.getvocal.ai) - Founded 2023. Governed hybrid human-AI agents for enterprise customer service across voice, chat, email, and messaging. $26M Series A led by Creandum (2025).
- [Gladia](https://www.gladia.io) - Founded 2022. Real-time speech-to-text and audio-intelligence API for developers and voice agents. $16M Series A led by XAnge (2024). Acquired by OVH Groupe (OVHcloud) in July 2026.
- [Remanence](https://remanencelabs.ai) - Founded 2026 by former H Company researchers who led post-training of the Holo models. Turns AI agent execution traces into reinforcement-learning environments to post-train open-weight models that customers own. $30M seed co-led by EQT Ventures and FirstMark (2026).
- [Photoroom](https://photoroom.com) - Founded 2019 (Y Combinator). GenAI image editing for e-commerce; profitable, with tens of millions of users.

### Health & Life Sciences

- [Nabla](https://nabla.com) - Clinical AI assistant that drafts medical notes from consultations. First partner of AMI Labs.
- [Owkin](https://www.owkin.com) - AI for biotech and drug discovery, combining federated learning with medical research.
- [Gleamer](https://www.gleamer.ai) - Founded 2017. AI copilot for radiology (bone trauma, chest, oncology CT), FDA-cleared and CE-marked. Acquired by RadNet for up to ~$270M in March 2026; now part of DeepHealth.
- [Aqemia](https://www.aqemia.com) - Drug discovery combining generative AI with physics-based modeling; partnerships with Sanofi and Servier.
- [Iktos](https://iktos.ai) - Generative AI and robotic synthesis platform for medicinal chemistry and drug design.
- [Orakl Oncology](https://www.orakl-oncology.com) - Founded 2023 as a Gustave Roussy spin-out (Villejuif). Combines patient-derived tumour organoids with AI to build "virtual patients" that predict cancer drug and clinical-trial response. $34M Series A co-led by Norrsken VC and Singular (2026).
- [Rivercell](https://rivercell.ai) - Founded 2025 by Yann Fleureau (co-founder of Cardiologs). Builds an AI virtual cell that predicts how human cells respond to drugs and genetic perturbations, trained on data from its own Paris wet lab. $25M seed led by HV Capital (2026).
- [Waiv](https://www.wearewaiv.com) - Spun out of Owkin in 2026 (formerly Owkin Dx). AI diagnostic tests that read digital pathology slides for precision oncology. $33M led by OTB Ventures and Alpha Intelligence Capital (2026).
- [Raidium](https://www.raidium.eu) - Founded 2022. Foundation models for radiology (Curia, with open weights on Hugging Face) and an AI-native imaging platform. €16M seed co-led by Newfund and Kurma Partners (2024).
- [Therapixel](https://www.therapixel.com) - Founded 2013 in Nice. MammoScreen, FDA-cleared AI that helps radiologists read 2D and 3D mammograms. €15M Series B (2022).
- [Median Technologies](https://mediantechnologies.com) - Founded 2002 in Sophia Antipolis, listed on Euronext. eyonis AI software for early cancer detection on medical imaging; eyonis LCS for lung cancer screening received FDA clearance and CE marking in 2026. €50M capital increase (2026).
- [WhiteLab Genomics](https://whitelabgx.com) - Founded 2019. AI platform for designing genomic medicines (gene-therapy payloads and delivery vectors). $26M Series B led by AVP (2026).
- [Volta Medical](https://www.volta-medical.com) - Founded 2016 in Marseille. AI software that guides catheter ablation for atrial fibrillation (FDA-cleared, CE-marked), validated in the randomized TAILORED-AF trial (Nature Medicine). €70M+ raised.
- [Diabeloop](https://www.diabeloop.com) - Founded 2015 in Grenoble as a CEA-Leti spin-off. Self-learning automated insulin delivery algorithms for type 1 diabetes; DBLG2 received FDA clearance in 2025. About $140M raised in total.
- [DentalMonitoring](https://dental-monitoring.com) - Founded 2014. AI remote orthodontic monitoring from smartphone scans (FDA De Novo-authorized), used by 13,000+ practices. ~$100M raised (2026).
- [Vocca](https://vocca.ai) - Founded 2024. Voice AI agents that answer, triage, and book patient calls for medical practices; 1M+ patient conversations a month. $20M Series A led by Norrsken VC (2026).
- [Parallel](https://beparallel.com) - Founded 2024 (YC). AI agents that operate hospital software like a human to automate administrative work such as medical coding. $20M Series A led by Index Ventures (2026).
- [Biolevate](https://www.biolevate.com) - Founded 2024. AI agent platform that turns scientific and regulatory knowledge into auditable workflows for drug development. €30M Series A co-led by RAISE France and Orange Ventures (2026).

### Vertical AI

- [Doctrine](https://www.doctrine.fr) - Legal intelligence platform; AI-powered search across French case law and legal data. Acquired by RELX (LexisNexis) in September 2026.
- [Alan](https://alan.com) - Health insurance built around an AI-driven member experience. €480M Series G led by Prosus at a €5.5B valuation (2026).
- [Animaj](https://www.animaj.com) - AI-native kids' media company (Pocoyo, Maya the Bee) with a proprietary animation pipeline. $85M raised (2025); backed by Google's AI Futures Fund.
- [Alta Ares](https://www.altaares.com) - Founded 2024. AI-powered air defence: computer-vision guidance (Pixel Lock) and drone/missile interceptors. €50M Series A led by Air Street Capital (2026).
- [Harmattan AI](https://harmattan.ai) - Founded 2024. AI-powered autonomous drones, counter-drone interceptors, and electronic-warfare systems for defence. $200M Series B led by Dassault Aviation at a $1.4B valuation (2026).
- [Comand AI](https://www.comand.ai) - Founded 2023. Prevail, an AI-native command-and-control suite of agents for military mission planning, deployed with French, German, and Ukrainian units. €32M Series A led by Blossom Capital, with Saab as strategic investor (2026).
- [Arlequin AI](https://arlequin.ai) - Founded 2024 in Paris. Topological neural networks, a non-LLM model architecture for analysing complex relationships in defence intelligence, anti-fraud and cybersecurity. €28M Series A co-led by redalpine and OTB Ventures, with Bpifrance's Defence Innovation Fund (2026).
- [Shift Technology](https://www.shift-technology.com) - Founded 2014. AI decisioning for insurers: fraud detection, claims automation, and underwriting. $220M Series D led by Advent International at a $1B+ valuation (2021).
- [Akur8](https://www.akur8.com) - Founded 2018. Transparent machine-learning platform for insurance pricing and reserving. $120M Series C co-led by One Peak and Partners Group (2024).
- [Wandercraft](https://www.wandercraft.eu) - Founded 2012. AI-controlled self-balancing exoskeletons and Calvin, an industrial humanoid robot developed with Renault. $75M Series D (2025).
- [Inbolt](https://www.inbolt.com) - Founded 2019. Real-time AI 3D-vision guidance that lets industrial robots adapt to moving or misplaced parts; integrated with Universal Robots and FANUC. ~$34M raised in total, most recently $12.5M led by Shift4Good (2026).
- [Pollen Robotics](https://www.pollen-robotics.com) - Founded 2016 in Bordeaux. Open-source robots for embodied-AI research, including the Reachy 2 humanoid and the Reachy Mini desktop robot (about 3,000 units shipped by end of 2025). Acquired by Hugging Face in April 2025.
- [EasyMile](https://easymile.com) - Founded 2014 in Toulouse. Driverless software for autonomous shuttles and baggage tractors, with Level 4 operations at Toulouse-Blagnac airport. €55M raised in 2021; acquired by Alvest Group in 2026 and merged into TLD Robotics.
- [Donecle](https://www.donecle.com) - Founded 2015 in Toulouse. Autonomous drones with AI-based damage detection for aircraft visual inspection, accepted in Airbus and Boeing maintenance procedures. €10M round led by IRDI and SWEN Capital Partners (2026).
- [Altrove](https://altrove.ai) - Paris-based. AI models and automated labs that design alternatives to critical materials, starting with rare-earth-free magnets. $10M seed led by Alven (2025).

## Research & Academia

- [Inria](https://www.inria.fr) - National institute for research in computer science. Birthplace of scikit-learn; its ALMAnaCH team produced CamemBERT and major French NLP resources.
- [CNRS](https://www.cnrs.fr) - National scientific research center; deep involvement in AI and ML research across labs.
- [École Polytechnique](https://www.polytechnique.edu) - Alma mater of several Mistral AI and Hugging Face co-founders, among many other AI leaders.
- [ENS (École Normale Supérieure)](https://www.ens.psl.eu) - Core training ground for French ML researchers.
- [PRAIRIE / PR\[AI\]RIE-PSAI](https://prairie-institute.fr) - Interdisciplinary AI research institute clustering top Paris-area labs.
- [European Future AI Initiative (EFAI)](https://www.elysee.fr/en/emmanuel-macron/2026/12/02/europe-launches-efai-a-landmark-public-private-venture-to-pioneer-sovereign-ai-research) - Non-profit open AI research lab launched in Paris in December 2026 by seven European countries and the European Commission, with an initial €800M over five years from private partners including AMD and Schwarz Digits. Operations expected to start in 2027.

## Infrastructure & Compute

- [Scaleway](https://www.scaleway.com/en/ai-supercomputers/) - French cloud provider offering GPU clusters and AI supercomputing (Nvidia H100 clusters).
- [OVHcloud](https://www.ovhcloud.com) - European sovereign cloud with managed AI and GPU instances. Released Olala mini, its first open-weight LLM (Apache 2.0), in November 2026, and acquired Gladia.
- [MountAIn](https://www.mountainedge.ai) - Founded 2025 near Grenoble. Edge-AI compiler and middleware (MountainCore) that deploys computer-vision models on sub-$10 microcontrollers; partners include Alif Semiconductor and Teledyne e2v. €7.3M seed from 360 Capital, Supernova Invest, and Crédit Agricole Alpes Développement (2026).
- [GENCI](https://www.genci.fr) - National agency for public HPC/AI compute: runs the Jean Zay AI supercomputer (hosted at CNRS/IDRIS, used to train BLOOM and Lucie) and coordinates the EuroHPC AI Factory France.
- [VSORA](https://vsora.com) - Founded 2015. Fabless designer of Jotunn8, a data-center AI inference chip (TSMC 5nm). ~$46M raised (2025).
- [SiPearl](https://sipearl.com) - Founded 2019. Fabless designer of Rhea, Europe's sovereign Arm-based HPC/AI processor; first Rhea1 chips delivered to Bull for the JUPITER exascale supercomputer (September 2026). €130M Series A (2025).
- [FlexAI](https://flex.ai) - Founded 2023 by Brijesh Tripathi (ex-Nvidia, Intel). Hardware-agnostic AI compute platform for training and managed inference across Nvidia, AMD, and other accelerators. $30M seed (2024).

## Investors

- [Bpifrance](https://www.bpifrance.fr) - Public investment bank; committed up to €10B to the French AI ecosystem by 2029. Shareholder in Mistral, H Company, Genesis AI, Animaj, and others.
- [Cathay Innovation](https://www.cathayinnovation.com) - Paris-headquartered global VC; co-led AMI Labs' seed and led Bioptimus's latest round.
- [Eurazeo](https://www.eurazeo.com) - Paris-based investment firm; co-led Gradium's seed and backed Aqemia.
- [Elaia](https://www.elaia.com) - Deep-tech VC, early backer of European AI startups (Giskard, Gleamer, Aqemia, Linkup).
- [Frst](https://www.frst.vc) - Early-stage French VC active in AI.
- [Kima Ventures](https://www.kimaventures.com) - Xavier Niel's prolific seed fund.

## Communities & Events

- [AI Action Summit](https://www.elysee.fr/en/sommet-pour-l-action-sur-l-ia) - Global heads-of-state AI summit hosted by France (Paris, 2025).
- [AI Now Summit 2026](https://mistral.ai/news/ai-now-summit-2026/) - Mistral AI's flagship enterprise summit (Paris, May 2026). Key announcements: industrial AI partnerships with Airbus, BMW, and ASML; Vibe agent launch; Les Ulis data center.
- [Station F](https://stationf.co) - The world's largest startup campus; home to AI programs and labs (Paris).
- [VivaTech](https://vivatech.com) - Europe's largest tech conference, held annually in Paris (next edition: June 16–19, 2027).
- [Paris ML Meetup](https://www.meetup.com/paris-machine-learning-applications-group/) - Long-running machine learning community meetup.

## People to Follow

### Founders & Executives

- [Arthur Mensch](https://www.linkedin.com/in/arthur-mensch/) - Co-founder & CEO, Mistral AI. Ex-Google DeepMind.
- [Guillaume Lample](https://x.com/GuillaumeLample) - Co-founder & Chief Scientist, Mistral AI. Ex-Meta (LLaMA).
- [Timothée Lacroix](https://mistral.ai/about) - Co-founder & CTO, Mistral AI. Ex-Meta (LLaMA).
- [Clément Delangue](https://x.com/ClementDelangue) - Co-founder & CEO, Hugging Face.
- [Julien Chaumond](https://huggingface.co/julien-c) - Co-founder & CTO, Hugging Face.
- [Thomas Wolf](https://x.com/Thom_Wolf) - Co-founder & Chief Science Officer, Hugging Face. Leads open science and the LeRobot open-source robotics effort.
- [Alexandre LeBrun](https://x.com/lxbrun) - CEO, AMI Labs; co-founder and chairman of Nabla. Founded Wit.ai (acquired by Facebook), ex-Meta FAIR.
- [Gautier Cloix](https://fr.linkedin.com/in/gautier-cloix) - CEO, H Company (since June 2025). Founded and led Palantir's French office.
- [Neil Zeghidour](https://slush.org/2026-speakers/neil-zeghidour) - Co-founder & CEO, Gradium; Kyutai co-founder. Ex-Google DeepMind, co-author of SoundStream.
- [Alexandre Défossez](https://github.com/adefossez) - Co-founder & Chief Scientist, Gradium; Kyutai co-founder. Ex-Meta FAIR; author of Demucs and first author of EnCodec.
- [Zhou Xian](https://huggingface.co/zhouxian) - Co-founder & CEO, Genesis AI. CMU robotics PhD; lead of the open-source Genesis physics engine.
- [Théophile Gervet](https://fr.linkedin.com/in/theophile-gervet) - Co-founder & President, Genesis AI. Former research scientist at Mistral AI.
- [Jean-Philippe Vert](https://jpvert.github.io) - Co-founder & CEO, Bioptimus. Former Chief R&D Officer at Owkin and Google Brain researcher.
- [Anastasia Stasenko](https://fr.linkedin.com/in/anastasia-stasenko) - Co-founder & CEO, Pleias. Builds open small language models trained on openly licensed data.
- [Pierre-Carl Langlais](https://vintagedata.org/) - Co-founder & CTO, Pleias; open-data and synthetic-pretraining researcher.
- [Julien Launay](https://www.linkedin.com/in/julienlaunay/) - Co-founder and former CEO, Adaptive ML (acquired by Datadog in June 2026). Previously led work on the Falcon open LLMs.
- [Pierre-Louis Cedoz](https://fr.linkedin.com/in/pierre-louis-cedoz-3b317ba7) - Co-founder & CEO, Remanence. Founding researcher and former CTO at H Company; previously worked on Gemini post-training at Google DeepMind.
- [Stanislas Polu](https://x.com/spolu) - Co-founder & CTO, Dust. Ex-OpenAI.
- [Matthieu Rouif](https://www.crunchbase.com/person/matthieu-rouif) - Co-founder & CEO, Photoroom. Ex-GoPro.
- [Jean-Charles Samuelian-Werve](https://alan.com/en/about/leadership-team) - Co-founder & CEO, Alan; non-operating co-founder and board member, Mistral AI.
- [Thomas Clozel](https://www.weforum.org/people/thomas-clozel) - Co-founder & CEO, Owkin. Former clinical hematologist.
- [Fanny Jaulin](https://www.universite-paris-saclay.fr/en/news/fanny-jaulin-cellular-architecture-bedside-patients) - Co-founder & CEO, Orakl Oncology. Inserm research director at Gustave Roussy; pairs tumour organoids with AI.
- [Sixte de Vauplane](https://www.animaj.com/about-us) - Co-founder & CEO, Animaj.
- [Hadrien Canter](https://press.airstreet.com/p/hadrien-canter-alta-ares) - Co-founder & CEO, Alta Ares. AI-guided air-defence interceptors.

### Researchers

- [Yann LeCun](https://x.com/ylecun) - Deep learning pioneer and Turing Award laureate; executive chairman of AMI Labs and NYU professor. Former Chief AI Scientist at Meta.
- [Joëlle Barral](https://www.linkedin.com/in/joellebarral) - Senior Director of Research & Engineering, Google DeepMind (Paris). Member of the UN Independent International Scientific Panel on AI (2026).
- [Patrick Pérez](https://ptrckprz.github.io/) - Research director, Google DeepMind (Paris). Co-founding CEO of Kyutai; ex-Valeo.ai, Inria, Microsoft Research.
- [Hervé Jégou](https://x.com/hjegou) - Researcher at Meta FAIR (Paris) and Kyutai co-founder. Created the Faiss library; co-author of DINOv2/DINOv3.
- [Francis Bach](https://www.di.ens.fr/~fbach) - Research director, Inria; head of the SIERRA machine learning team at ENS. Leading theorist in optimization and learning theory.
- [Cordelia Schmid](https://cordeliaschmid.github.io) - Research director, Inria (Grenoble), and researcher at Google. Computer vision pioneer.
- [Stéphane Mallat](https://www.college-de-france.fr/fr/chaire/stephane-mallat-sciences-des-donnees-chaire-statutaire/biography) - Professor, Collège de France (Data Science chair). Wavelet pioneer working on the mathematics of deep learning; 2025 CNRS gold medal.
- [Gabriel Peyré](https://en.wikipedia.org/wiki/Gabriel_Peyr%C3%A9) - CNRS research director and professor, ENS-PSL. Optimal transport for machine learning.
- [Jean Ponce](https://www.di.ens.fr/~ponce) - Professor, ENS-PSL, and Global Distinguished Professor, NYU. Computer vision pioneer; co-founder of the PRAIRIE AI institute.
- [Julien Mairal](https://thoth.inrialpes.fr/people/mairal) - Senior researcher, Inria Grenoble; head of the Thoth team. Optimization and sparse coding.
- [Benoît Sagot](https://www.college-de-france.fr/fr/chaire/benoit-sagot-informatique-et-sciences-numeriques-chaire-annuelle/biography) - Research director, Inria; head of the ALMAnaCH NLP team. Co-creator of CamemBERT.
- [Gaël Varoquaux](https://gael-varoquaux.info) - Inria research director; co-founder of scikit-learn and Chief Science Officer of Probabl.
- [Claire Monteleoni](https://www.inria.fr/fr/arches) - Research director, Inria Paris; co-leads the ARCHES team. Climate informatics pioneer; Choose France Chair in AI.
- [Jean-Rémi King](https://kingjr.github.io) - CNRS researcher (ENS-PSL) on secondment to Meta FAIR Paris, where he leads the Brain & AI team. Decoding language from non-invasive brain recordings.
- [Emmanuel Dupoux](https://cognition.ens.fr/en/member/630/emmanuel-dupoux) - Professor, EHESS/ENS, and researcher at Meta FAIR. Speech and language learning inspired by infant development.

## Contributing

Contributions are welcome. To add or update an entry:

1. Fork the repo and edit `README.md`.
2. Keep the format: `[Name](url) - Short description.`
3. Add only actors that **build** AI in France (labs, models, tools, AI-native companies, research, investors, communities, or people directly shaping the ecosystem).
4. Keep descriptions factual and concise — no marketing language.
5. Open a pull request explaining why the entry belongs here.

Please read [contributing.md](contributing.md) before submitting.

## Footnotes

*This list reflects a December 2026 snapshot of a fast-moving ecosystem. ...*
