# General

The workshop assumes confident knowledge of the command line, python scripting and package management. 

Some familiarity with Ollama (see below) is advantageous to run video operators that requires a LLM (large language model) or VLM (vision language model).

Many FrameSense operators make use of Docker, so ensuring that it is properly installed and running on your machine is necessary. However direct interactions with Docker shouldn't be needed as FrameSense provides an abstraction over it.

It's advisable to have at least 15GB of space left on your drive due to the size of the input data, LLMs and Docker containers.

# Docker

How to [install Docker](https://docs.docker.com/get-started/get-docker/).

To test if Docker is running properly on your machine:

`docker run hello-world`

Should return something like 
```bash
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

## Allowing Docker to use your GPU

If you have a GPU on your laptop, some FrameSense operators will run considerably faster [if you configure Docker to access your GPU](https://github.com/kingsdigitallab/framesense#gpu-access).

# Ollama

Ollama is a user friendly engine that runs LLMs on your own machine. It can run small LLMs without a GPU, albeit at a much slower pace.

[How to install Ollama](https://ollama.com/download).

[List of models supported by Ollama](https://ollama.com/search). [VLMs, Vision models](https://ollama.com/search?c=vision).

To download a LLM:

`ollama pull MODELNAME`, e.g. `ollama pull gemma3:4b`

Note that each small models typically take between 3 and 10GB of disk space.

To list the models downloaded to your computers:

`ollama ls`

## Models needed for the workshop

`ollama pull gemma3:4b`

# Framesense

## Installation

1. Clone the FrameSense repository

`git clone https://github.com/kingsdigitallab/framesense`

2. Create a python virtual environment

```bash
python3 -m venv venv  # or python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

3. Run a series of operators

The command below runs a subset of FrameSense operators that will be covered during the workshop.
The very first time you run an operator, its docker containers will be downloaded and built which may take a few minutes.
If the following command ends with "Test suite completed without errors", you should be all set for the workshop.

```bash
cd tests
bash prep-workshop.bash
```

If that works you may also try the transcription-related operators:

```bash
cd tests
bash test.bash
```

## Context

For more information about FrameSense you can check [its readme page](https://github.com/kingsdigitallab/framesense). The workshop will cover those aspects in more details.
