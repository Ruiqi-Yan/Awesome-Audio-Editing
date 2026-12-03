# Awesome-Audio-Editing [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/Ruiqi-Yan/Awesome-Audio-Editing)
A curated list of models, benchmarks, tools and guides for audio editing  
<img height=30 src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png"/> Welcome to PR if you want to add some resources.

## Table of Contents
- [Challenges](#challenges)
- [Benchmarks](#benchmarks)
  - [General-Purpose Audio Editing](#general-purpose-audio-editing)
  - [Speech Editing](#speech-editing)
  - [Music Editing](#music-editing)
- [Datasets](#datasets)
  - [Speech Editing](#speech-editing-1)
- [Models](#models)
  - [Speech Editing](#speech-editing-2)
  - [Audio Editing](#audio-editing)
  - [Music Editing](#music-editing-1)
- [Tools](#tools)

## Challenges
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-12 | **AudioSmith — Local-first macOS TTS, voice cloning, audiobooks & dubbing studio (AGPL-3.0)** | [Website](https://actnow.dev/audiosmith) / [GitHub](https://github.com/hehehai/AudioSmith) |
| 2027 | **Audio-Editing-Challenge (ICASSP 2027)** | [GitHub](https://github.com/Audio-Editing-Challenge/Audio-Editing-Challenge#about-the-challenge)/[Challenge Website](https://audio-editing-challenge.github.io/) |



## Benchmarks

### General-Purpose Audio Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-11 | **Complex & Selective Audio Editing Benchmarks (SteerSound)** | [arXiv](https://arxiv.org/abs/2611.10630)/[GitHub](https://github.com/GeWu-Lab/SteerSound)/[HuggingFace](https://huggingface.co/datasets/GeWu-Lab/SteerSound)/[Demo](https://gewu-lab.github.io/SteerSound/) |
| 2026-06 | **MMAE: A Massive Multitask Audio Editing Benchmark** | [arXiv](https://arxiv.org/abs/2606.07229)/[Github](https://github.com/ddlBoJack/MMAE)/[HuggingFace](https://huggingface.co/datasets/BoJack/MMAE) |

### Speech Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-10 | **TimbreEdit-Bench & IntraTTS-Bench (EDICT)** | [arXiv](https://arxiv.org/abs/2610.11437)/[Demo](https://danny-nus.github.io/EDICT-demopage/) |
| 2026-10 | **AnyEditBench** | [arXiv](https://arxiv.org/abs/2610.15665)/[HuggingFace](https://huggingface.co/datasets/Ririiiii/anyeditbench)/[Demo](https://any-edit.github.io/) |
| 2026-09 | **SEmoEditBench** | [arXiv](https://arxiv.org/abs/2609.34648)/[Github](https://github.com/imxtx/SEmoEdit/tree/main/SEmoEditBench)/[Demo](https://semoedit.pages.dev/) |
| 2026-08 | **doteBench** | [arXiv](https://arxiv.org/abs/2608.02673)/[Github](https://github.com/studio-dots-ai/doteBench) |
| 2026-06 | **SpeechEditBench: A Bilingual Multi-Attribute Benchmark for Instruction-Guided Speech Editing** | [arXiv](https://arxiv.org/abs/2606.01804)/[Github](https://github.com/daxintan-cuhk/SpeechEditBench)/[HuggingFace](https://huggingface.co/datasets/DiscreteSpeech/SpeechEditBench) |
| 2025-11 | **Ming-Freeform-Audio-Edit** | [arXiv](https://arxiv.org/abs/2511.05516)/[Github](https://github.com/inclusionAI/Ming-Freeform-Audio-Edit)/[HuggingFace](https://huggingface.co/datasets/inclusionAI/Ming-Freeform-Audio-Edit-Benchmark) |
| 2025-11 | **Step-Audio-Edit-Benchmark** | [arXiv](https://arxiv.org/abs/2511.03601)/[Github](https://github.com/stepfun-ai/Step-Audio-Edit-Benchmark) |
| 2025-09 | **ISSE: An Instruction-Guided Speech Style Editing Dataset and Benchmark** | [arXiv](https://arxiv.org/abs/2509.24570)/[HuggingFace](https://huggingface.co/datasets/Ainncy/ISSE)/[Demo](https://ychenn1.github.io/ISSE/) |

### Music Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-10 | **AnyEditBench** | [arXiv](https://arxiv.org/abs/2610.15665)/[HuggingFace](https://huggingface.co/datasets/Ririiiii/anyeditbench)/[Demo](https://any-edit.github.io/) |
| 2026-03 | **LyricEditBench: The First Benchmark for Melody-Preserving Lyric Modification Evaluation** | [arXiv](https://arxiv.org/abs/2603.24589)/[Github](https://github.com/ASLP-lab/YingMusic-Singer-Plus)/[HuggingFace](https://huggingface.co/datasets/ASLP-lab/LyricEditBench) |
| 2025-12 | **Evaluating Music Context Preservation: A Multi-facet Framework for Music Editing Systems** | [arXiv](https://arxiv.org/abs/2512.14629)/[Github](https://github.com/Yashvishe13/MuseCPEval) |

## Datasets

### Speech Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-11 | **VoxCanvas-41M: A Large-Scale Bilingual Dataset for Instruction-Based Speech Editing and Its Learning Dynamics**<br>About 41M Chinese/English editing pairs covering single-span, multi-span and location-reference content editing, plus insertion/deletion of nonverbal vocalizations. Also releases refined Emilia transcripts in six languages, re-transcribed with Qwen3-ASR-1.7B, for TTS training. | [arXiv](https://arxiv.org/abs/2611.08251)/[GitHub](https://github.com/ZhikangNiu/VoxCanvas)/[HuggingFace](https://huggingface.co/datasets/zkniu/VoxCanvas)/[Demo](https://zhikangniu.github.io/voxcanvas/) |
| 2026-06 | **FineEdit: A Structured Paired Dataset for Controllable TTS** | [arXiv](https://arxiv.org/abs/2606.19209)/[Github](https://github.com/thuhcsi/FineEdit) |
| 2026-06 | **GigaEdit-S** | [arXiv](https://arxiv.org/abs/2601.05329)/[HuggingFace](https://huggingface.co/datasets/CJY/GigaEdit-S) |

## Models

### Speech Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-10 | **Fish Audio Drama 3 Technical Report** | [arXiv](https://arxiv.org/abs/2610.18010)/[GitHub](https://github.com/fishaudio/fish-speech)/[HuggingFace](https://huggingface.co/fishaudio/drama-3)/[Demo](https://fish.audio/) |
| 2026-10 | **EDICT: Edit Who Speaks, Control How They Speak: Global Timbre Editing and Local Instruction Control for TTS** | [arXiv](https://arxiv.org/abs/2610.11437)/[Demo](https://danny-nus.github.io/EDICT-demopage/) |
| 2026-10 | **AnyEdit: A Unified Framework for Speech and Singing Voice Editing with Real-World Environmental Consistency** | [arXiv](https://arxiv.org/abs/2610.15665)/[Demo](https://any-edit.github.io/) |
| 2026-09 | **SEmoEdit: Probing and Harnessing the Editability of Pre-trained Speech Flows** | [arXiv](https://arxiv.org/abs/2609.34648)/[Github](https://github.com/imxtx/SEmoEdit)/[Demo](https://semoedit.pages.dev/) |
| 2026-09 | **AuK Technical Report: An Open-Source Foundational Model for Speech Generation and Editing** | [arXiv](https://arxiv.org/abs/2609.08936)/[Github](https://github.com/Tencent-Hunyuan/AuK)/[HuggingFace](https://huggingface.co/tencent/AuK)/[ModelScope](https://modelscope.cn/models/Tencent-Hunyuan/AuK)/[Demo](https://auk-project.github.io/) |
| 2026-08 | **FireRedAudio: A General-Purpose Audio Language Model with Decoupled Continuous Representations for Understanding and Generation** | [arXiv](https://arxiv.org/abs/2608.24168)/[Github](https://github.com/FireRedTeam/FireRedAudio)/[HuggingFace](https://huggingface.co/FireRedTeam/FireRedAudio)/[ModelScope](https://www.modelscope.cn/models/FireRedTeam/FireRedAudio)/[Demo](https://fireredteam.github.io/demos/fireredaudio/) |
| 2026-08 | **FireRedTTS3: Unified Speech Generation and Editing with Semantically Enriched Speech Representations** | [arXiv](https://arxiv.org/abs/2608.17492)/[Github](https://github.com/FireRedTeam/FireRedTTS3)/[HuggingFace](https://huggingface.co/FireRedTeam/FireRedTTS3)/[Demo](https://fireredteam.github.io/demos/firered_tts_3/) |
| 2026-08 | **VoiceDesigner: Text-to-Voice Generation and Editing via Unified Diffusion Modeling and Data Augmentation** | [arXiv](https://arxiv.org/abs/2608.13613)/[Demo](https://voicedesigner-demo.github.io/) |
| 2026-08 | **Multi Codec Discrete Diffusion Model for Text Guided Speech Inpainting and Editing** | [arXiv](https://arxiv.org/abs/2608.06424) |
| 2026-08 | **dots.tts.edit: Precisely Controlled Speech Editing with a Continuous Autoregressive Model** | [arXiv](https://arxiv.org/abs/2608.02673)/[Github](https://github.com/studio-dots-ai/dots.tts)/[HuggingFace](https://huggingface.co/dots-studio/dots.tts.edit)/[Demo](https://huggingface.co/spaces/dots-studio/dots.tts.edit-demo) |
| 2026-06 | **UniSAE: Unified Speech Attribute Editing on Speaker, Emotion and Low-Level Content via Discrete Phonetic Posteriorgram Modelling** | [arXiv](https://arxiv.org/abs/2606.31128)/[Demo](https://anonymous260213.github.io/mydemo/) |
| 2026-05 | **CosyEdit2: Speech-Editing-Oriented Reinforcement Learning Unlocks Better Zero-Shot TTS** | [arXiv](https://arxiv.org/abs/2605.25930)/[Demo](https://cjy1018.github.io/CosyEdit2) |
| 2026-02 | **Edit Content, Preserve Acoustics: Imperceptible Text-Based Speech Editing via Self-Consistency Rewards** | [arXiv](https://arxiv.org/abs/2602.00560) |
| 2026-01 | **CosyEdit: Unlocking End-to-End Speech Editing Capability from Zero-Shot Text-to-Speech Models** | [arXiv](https://arxiv.org/abs/2601.05329)/[Github](https://github.com/CJY1018/CosyEdit)/[HuggingFace](https://huggingface.co/CJY/CosyEdit)/[Demo](https://cjy1018.github.io/CosyEditDemoPage/) |
| 2025-12 | **MiMo-Audio: Audio Language Models are Few-Shot Learners** | [arXiv](https://arxiv.org/abs/2512.23808)/[Github](https://github.com/XiaomiMiMo/MiMo-Audio)/[HuggingFace](https://huggingface.co/collections/XiaomiMiMo/mimo-audio-68cc7202692c27dae881cce0) |
| 2025-11 | **Ming-UniAudio: Speech LLM for Joint Understanding, Generation and Editing with Unified Representation** | [arXiv](https://arxiv.org/abs/2511.05516)/[Github](https://github.com/inclusionAI/Ming-UniAudio)/[HuggingFace](https://huggingface.co/inclusionAI/Ming-UniAudio-16B-A3B)/[Demo](https://xqacmer.github.io/Ming-Unitok-Audio.github.io/) |
| 2025-11 | **Step-Audio-EditX Technical Report** | [arXiv](https://arxiv.org/abs/2511.03601)/[Github](https://github.com/stepfun-ai/Step-Audio-EditX)/[HuggingFace](https://huggingface.co/stepfun-ai/Step-Audio-EditX)/[Demo](https://stepaudiollm.github.io/step-audio-editx/) |
| 2025-11 | **VoiceCraft-X: Unifying Multilingual, Voice-Cloning Speech Synthesis and Speech Editing** | [arXiv](https://arxiv.org/abs/2511.12347)/[Github](https://github.com/zszheng147/VoiceCraft-X) |
| 2024-09 | **SSR-Speech: Towards Stable, Safe and Robust Zero-shot Text-based Speech Editing and Synthesis** | [arXiv](https://arxiv.org/abs/2409.07556)/[Github](https://github.com/WangHelin1997/SSR-Speech)/[HuggingFace](https://huggingface.co/westbrook/SSR-Speech-Mandarin) |
| 2024-07 | **Speech Editing – a Summary** | [arXiv](https://arxiv.org/abs/2407.17172) |
| 2024-05 | **InstructSpeech: Following Speech Editing Instructions via Large Language Models** | [Paper](https://openreview.net/forum?id=xlWcdtCyOC)/[Demo](https://instructspeech.github.io/) |
| 2024-03 | **VoiceCraft: Zero-Shot Speech Editing and Text-to-Speech in the Wild** | [arXiv](https://arxiv.org/abs/2403.16973)/[Github](https://github.com/jasonppy/VoiceCraft)/[Demo](https://jasonppy.github.io/VoiceCraft_web) |
| 2023-05 | **FluentSpeech: Stutter-Oriented Automatic Speech Editing with Context-Aware Diffusion Models** | [arXiv](https://arxiv.org/abs/2305.13612)/[Github](https://github.com/Zain-Jiang/Speech-Editing-Toolkit) |


### Audio Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-11 | **SteerSound: Steer Unified Audio Editing Toward Reliable Source Selection** | [arXiv](https://arxiv.org/abs/2611.10630)/[GitHub](https://github.com/GeWu-Lab/SteerSound)/[HuggingFace](https://huggingface.co/GeWu-Lab/SteerSound)/[Demo](https://gewu-lab.github.io/SteerSound/) |
| 2026-09 | **One-Stage Multi-Task Instruction-Guided 3D Spatial Audio Editing** | [arXiv](https://arxiv.org/abs/2609.04975)/[Github](https://github.com/MM-Speech/SwanWeave)/[Demo](https://swanaigc.github.io/#swanweave) |
| 2026-06 | **Bagpiper-Edit: Zero-Shot Open-Ended Audio Editing via Rich-Caption** | [arXiv](https://arxiv.org/abs/2606.21227)/[Github](https://github.com/HsunGong/espnet)/[Demo](https://bagpiper-edit.github.io/) |
| 2026-06 | **DirectAudioEdit: Inversion-Free Text-Guided Audio Editing via Diffusion Prediction Contrast** | [arXiv](https://arxiv.org/abs/2606.07356)/[Demo](https://directaudioedit.github.io/) |
| 2026-05 | **UNISON: A Unified Sound Generation and Editing Framework via Deep LLM Fusion** | [arXiv](https://arxiv.org/abs/2605.31530)/[Github](https://github.com/lizhaoqing/UNISON)/[Demo](https://lizhaoqing.github.io/UNISON-demo/) |
| 2026-05 | **SpongeBob: Sync-Aware Harmonious Audio-Visual Generative Editing** | [arXiv](https://arxiv.org/abs/2605.25193)/[Github](https://github.com/HY-SpongeBob/HY-SpongeBob)/[Demo](https://hy-spongebob.github.io/) |
| 2026-04 | **Audio-Omni: Extending Multi-modal Understanding to Versatile Audio Generation and Editing** | [arXiv](https://arxiv.org/abs/2604.10708)/[Github](https://github.com/ZeyueT/Audio-Omni)/[HuggingFace](https://huggingface.co/HKUSTAudio/Audio-Omni)/[Demo](https://zeyuet.github.io/Audio-Omni/) |
| 2026-04 | **VoiceToInstrument: Convert voice to instrumental tracks using AI** | [HomePage](https://voicetoinstrument.com)/[Blog](https://voicetoinstrument.com/blog/claude-skill-voice-to-instrument-guide) |
| 2026-02 | **Bagpiper: Solving Open-Ended Audio Tasks via Rich Captions** | [arXiv](https://arxiv.org/abs/2602.05220)/[Demo](https://bagpiper-cmu.github.io/) |
| 2026-02 | **AudioChat: Unified Audio Storytelling, Editing, and Understanding with Transfusion Forcing** | [arXiv](https://arxiv.org/abs/2602.17097)/[Demo](https://wanchichen.github.io/audiochat/) |
| 2025-12 | **MMEDIT: A Unified Framework for Multi-Type Audio Editing via Audio Language Model** | [arXiv](https://arxiv.org/abs/2512.20339)/[Github](https://github.com/ty0402/MMEdit)/[HuggingFace](https://huggingface.co/CocoBro/MMEdit)/[Demo](https://ty0402.github.io/MMEditing/) |
| 2025-10 | **SAO-Instruct: Free-form Audio Editing using Natural Language Instructions** | [arXiv](https://arxiv.org/abs/2510.22795)/[Github](https://github.com/eth-disco/sao-instruct)/[Demo](https://eth-disco.github.io/sao-instruct) |
| 2025-10 | **UALM: Unified Audio Language Model for Understanding, Generation and Reasoning** | [arXiv](https://arxiv.org/abs/2510.12000) |
| 2025-09 | **Guiding Audio Editing with Audio Language Model** | [arXiv](https://arxiv.org/abs/2509.21625)/[Github](https://github.com/penn-waves-lab/SmartDJ) |
| 2025-09 | **Recomposer: Event-roll-guided generative audio editing** | [arXiv](https://arxiv.org/abs/2509.05256) |
| 2025-06 | **ThinkSound: Chain-of-Thought Reasoning in Multimodal Large Language Models for Audio Generation and Editing** | [arXiv](https://arxiv.org/abs/2506.21448)/[Github](https://github.com/liuhuadai/ThinkSound)/[Demo](https://ThinkSound-Project.github.io) |
| 2025-05 | **AudioMorphix: Training-free audio editing with diffusion probabilistic models** | [arXiv](https://arxiv.org/abs/2505.16076)/[Github](https://github.com/JinhuaLiang/AudioMorphix)/[Demo](https://jinhualiang.github.io/AudioMorphix-Demo/) |
| 2024-09 | **AudioEditor: A Training-Free Diffusion-Based Audio Editing Framework** | [arXiv](https://arxiv.org/abs/2409.12466)/[Github](https://github.com/NKU-HLT/AudioEditor)/[Demo](https://kiri0824.github.io/AudioEditor-demo-page/) |
| 2024-06 | **Prompt-guided Precise Audio Editing with Diffusion Models** | [arXiv](https://arxiv.org/abs/2406.04350) |
| 2024-03 | **WavCraft: Audio Editing and Generation with Large Language Models** | [arXiv](https://arxiv.org/abs/2403.09527)/[Github](https://github.com/JinhuaLiang/WavCraft)/[Demo](https://first-riddle-7e9.notion.site/WavCraft-Demo-40c079fc82ca411ca0520b9d65abd3f5) |
| 2024-02 | **Zero-Shot Unsupervised and Text-Based Audio Editing Using DDPM Inversion** | [arXiv](https://arxiv.org/abs/2402.10009)/[Github](https://github.com/HilaManor/AudioEditingCode)/[Demo](https://hilamanor.github.io/AudioEditing) |
| 2023-04 | **AUDIT: Audio Editing by Following Instructions with Latent Diffusion Models** | [arXiv](https://arxiv.org/abs/2304.00830)/[Demo](https://audit-demo.github.io/) |


### Music Editing
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-10 | **AnyEdit: A Unified Framework for Speech and Singing Voice Editing with Real-World Environmental Consistency** | [arXiv](https://arxiv.org/abs/2610.15665)/[Demo](https://any-edit.github.io/) |
| 2026-09 | **AURA: Unified Multimodal Framework for Conversational Music Editing** | [arXiv](https://arxiv.org/abs/2609.14344)/[Github](https://github.com/OpenRB-Lab/AURA)/[HuggingFace](https://huggingface.co/OpenRB-Lab/AURA)/[Demo](https://openrb-lab.github.io/AURA-demo/) |
| 2026-08 | **CLASVS: Continuous-Latent Autoregression for Melody-Preserving Lyric Editing in Singing Voice Synthesis** | [arXiv](https://arxiv.org/abs/2608.03253)/[Demo](https://piedpiperg.github.io/clasvs-demo/) |
| 2026-08 | **P-MUSE: Prompt-MIDI-Optional Model for Unified Instrumental Music Synthesis and Editing** | [arXiv](https://arxiv.org/abs/2608.01920)/[Github](https://github.com/FEAfeatherTHER/P-MUSE-eval)/[Demo](https://p-muse.github.io/) |
| 2026-07 | **RIME: Enabling Large-Scale Agentic Music Post-Production** | [arXiv](https://arxiv.org/abs/2607.19605) |
| 2026-02 | **ACE-Step 1.5: Pushing the Boundaries of Open-Source Music Generation** | [arXiv](https://arxiv.org/abs/2602.00744)/[Demo](https://ace-step.github.io/ace-step-v1.5.github.io/) |
| 2025-11 | **Melodia: Training-Free Music Editing Guided by Attention Probing in Diffusion Models** | [arXiv](https://arxiv.org/abs/2511.08252) |
| 2025-11 | **MusRec: Zero-Shot Text-to-Music Editing via Rectified Flow and Diffusion Transformers** | [arXiv](https://arxiv.org/abs/2511.04376) |
| 2025-06 | **ACE-Step: A Step Towards Music Generation Foundation Model** | [arXiv](https://arxiv.org/abs/2506.00045)/[Github](https://github.com/ace-step/ACE-Step)/[HuggingFace](https://huggingface.co/ACE-Step/ACE-Step-v1-3.5B) |
| 2025-04 | **SteerMusic: Enhanced Musical Consistency for Zero-shot Text-guided and Personalized Music Editing** | [arXiv](https://arxiv.org/abs/2504.10826)/[Github](https://github.com/sony/steermusic)/[Demo](https://steermusic.pages.dev/) |
| 2024-12 | **SongEditor: Adapting Zero-Shot Song Generation Language Model as a Multi-Task Editor** | [arXiv](https://arxiv.org/abs/2412.13786)/[Demo](https://cypress-yang.github.io/SongEditor_demo/) |
| 2024-07 | **High Fidelity Text-Guided Music Editing via Single-Stage Flow Matching (MelodyFlow)** | [arXiv](https://arxiv.org/abs/2407.03648)/[Demo](https://melodyflow.github.io)/[HuggingFace](https://huggingface.co/spaces/facebook/melodyflow) |
| 2024-05 | **Instruct-MusicGen: Unlocking Text-to-Music Editing for Music Language Models via Instruction Tuning** | [arXiv](https://arxiv.org/abs/2405.18386)/[Github](https://github.com/ldzhangyx/instruct-musicgen)/[Demo](https://bit.ly/instruct-musicgen) |
| 2024-05 | **DITTO-2: Distilled Diffusion Inference-Time T-Optimization for Music Generation** | [arXiv](https://arxiv.org/abs/2405.20289)/[Demo](https://ditto-music.github.io/ditto2/) |
| 2024-02 | **MusicMagus: Zero-Shot Text-to-Music Editing via Diffusion Models** | [arXiv](https://arxiv.org/abs/2402.06178)/[Github](https://github.com/ldzhangyx/MusicMagus)/[Demo](https://bit.ly/musicmagus-demo) |
| 2024-01 | **DITTO: Diffusion Inference-Time T-Optimization for Music Generation** | [arXiv](https://arxiv.org/abs/2401.12179)/[Demo](https://ditto-music.github.io/web/) |
| 2023-10 | **Loop Copilot: Conducting AI Ensembles for Music Generation and Iterative Editing** | [arXiv](https://arxiv.org/abs/2310.12404)/[Github](https://github.com/ldzhangyx/loop-copilot) |


## Tools
| &nbsp;&nbsp;&nbsp;&nbsp;Date&nbsp;&nbsp;&nbsp;&nbsp; | Title | Relevant&nbsp;Resources |
|:--------:|:------|:------:|
| 2026-10 | **QuietTake Noise Remover (browser-local web app)** | [Website](https://noiseremover.site/) |
| 2026-10 | **Practical Web Tools Studio — Audio Workstation (browser-local)** | [Website](https://practicalwebtools.com/studio/audio-workstation) |
| 2026-10 | **Vocal Separator (online vocal and four-stem separation)** | [Website](https://vocalseparator.com/) |
| 2026-11 | **SoundTool (67 free browser audio tools: vocal isolation, audio-to-text, beat maker, 30+ virtual instruments)** | [Website](https://soundtool.tools/) |
| 2026-10 | **dots.tts.edit Data Pipeline (speech-editing dataset generation)** | [GitHub](https://github.com/studio-dots-ai/dots.tts.edit-data-pipeline) |
| 2026-09 | **Remove Audio: Remove Music from Video (web app)** | [Website](https://remove-audio.com/tools/remove-music-from-video) |
| 2026-08 | **Remove Background Noise (web app)** | [Website](https://removebackgroundnoise.app/) |
| 2025-12 | **SAM Audio: Segment Anything in Audio** | [arXiv](https://arxiv.org/abs/2512.18099)/[Github](https://github.com/facebookresearch/sam-audio) |


