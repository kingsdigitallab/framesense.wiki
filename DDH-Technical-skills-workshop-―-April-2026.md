# FrameSense Workshop — Programme

**Series:** Digital Humanities Technical Skills
**Date:** 29 April 2026
**Venue:** King's College London
**Duration:** 2 hours  
**Facilitators:** Geoffroy Noël · Daniel Chávez Heras

---

## Overview

This workshop introduces FrameSense — a modular, command-line tool for processing large video collections. Participants will learn the tool's design principles, follow a live walkthrough using real video data, and (for those with Python experience) learn how to write their own operators.

FrameSense is a home-grown DDH-KDL tool, being actively developed by [Geoffroy Noël](https://www.kcl.ac.uk/people/geoffroy-noel), senior research software engineer at [King's Digital Lab](https://kdl.kcl.ac.uk/), initially to be used in the Sculpting Time with Computers PoC and now being sued in the [Intelligent Systems for Screen Archives (ISSA)](https://www.kcl.ac.uk/research/issa) project. The tool is still evolving, yet its modular design has already proven useful more generally. Participants in this workshop can expect to learn its basic functionality and have the opportunity to contribute to its development road map.


---

## Participant Requirements

Participants can attend in one of two tracks and expect to cover the following:

**Track A — User track** (follow the walkthrough, explore built-in operators)
- Basic command-line use (navigating directories, running commands)
- Basic Git (cloning a repository)
- Python virtual environments (creating and activating a venv)
- Docker or Singularity installed and working on their machine

**Track B — Designer track** (all of the above, plus writing a custom operator)
- Intermediate to advanced Python (classes, inheritance, abstract methods)
- Basic understanding of containers (what a Dockerfile does, volume mounts)
- Familiarity with the concept of a processing pipeline

Participants who are unsure can default to track A and decide if they want to progress to track B.

---

## Programme

### Part 1 — Context and motivation *(15 min · Daniel Chávez Heras)*

Why FrameSense exists: the challenge of working with large moving image collections for research. What gap FrameSense was designed to fill, and why no existing general-purpose tool was sufficient. Brief introduction to the dataset to be used in the walkthrough.

### Part 2 — Architecture and design principles *(20 min · Geoffroy Noël)*

The conceptual data model: Collection → Video → Clip → Shot → Frame. What an operator is, how operators are named (`make_shots_scenedetect` = action + unit + method), and how the tool's modular architecture makes it easy to extend. The four design pillars: modular, incremental, HPC-friendly, portable. How containers isolate each operator's dependencies, and what that means in practice for Docker and Singularity environments.

### Part 3 — Guided walkthrough with real TV archive data *(35 min · both)*

- We check that everyone has the data and a working copy of FrameSense

A complete pipeline run on a prepared dataset, with everyone following along. We will work through the following operators in sequence, inspecting outputs at each stage and discussing what the results mean for research:

| Step | Operator | What it does |
|------|----------|--------------|
| 1 | `make_clips_ffmpeg` | Extract a clip from the video using an annotation file |
| 2 | `make_shots_scenedetect` | Segment the clip into shots |
| 3 | `make_frames_ffmpeg` | Extract key frames from each shot |
| 4 | `scale_frames_sssabet` | Classify shot scale (close-up, wide, etc.) |
| 5 | `answer_frames_ollama` | Run a research question against frames using a vision LLM |

Along the way we will demonstrate the `-f` filter flag, `--dry-run`, and `-v` verbose mode as safe ways to explore operations before committing them. We will also look at the output folder structure so participants understand where results are written and how they build incrementally.

### Break *(5 min)*

### Part 4 — Writing your own operator *(25 min · Geoffroy · Track B focus)*

An introduction to the base `Operator` class and what every custom operator must implement. Topics covered:

- Inheriting from `Operator` and implementing `_apply()`
- Declaring supported arguments via `get_supported_arguments()`
- Reading and writing parameters with `params.json`
- Writing a minimal `Dockerfile` for operator dependencies
- The naming convention and folder structure (`operators/my_operator_name/operator.py`)
- Atomicity: only persisting valid, complete outputs

Geoffroy will provide a skeleton operator as a starting point. Track B participants will attempt to adapt it during the session, with time for questions. A suggested exercise will be provided in advance (see Preparation section below).

### Part 6 — Discussion, feedback and next steps *(10 min · Daniel Chávez Heras)*

Open discussion: what research questions could FrameSense address in your own work? What core operators are missing? Known current limitations. How to contribute via the GitHub issue tracker.

---

## Pre-workshop preparation

**Before the workshop**, all participants must do the following:

### FrameSense
1. Clone the repository (https://github.com/kingsdigitallab/framesense)
2. Copy `docs/collections.json` to your data folder and configure paths
3. Copy `docs/.env` alongside `framesense.py` and set `FRAMESENSE_COLLECTIONS`
4. Create and activate a Python virtual environment
5. `pip install -r requirements.txt`
6. Run `python framesense.py operators` to confirm a working installation

Participants who hit problems should flag them before the workshop, as we will assume everyone has a working copy of FrameSense for the walkthrough.

### Docker

### Ollama


## Preparation Checklist

1. FrameSense is correctly installed
2. Docker is correctly installed
3. Ollama is correctly installed


---

## Resources

- FrameSense Repository: https://github.com/kingsdigitallab/framesense
- [Docker Engine](https://docs.docker.com/engine/install) (for Linux) [Docker Desktop](https://docs.docker.com/desktop/) for Windows/Mac
- [Ollama installation](https://ollama.com/download)

