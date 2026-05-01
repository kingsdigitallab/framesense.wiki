# General

The workshop assumes confident knowledge of the command line and python scripting. 

Some familiarity with Ollama (see below) is advantageous to run video operators that requires a LLM (large language model) or VLM (vision language model).

Many FrameSense operators make use of Docker, so ensuring that it is properly installed and running on your machine is necessary. However direct interactions with Docker shouldn't be needed as FrameSense provides an abstraction over it.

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

TOOO: recommended models for the workshop.

# Framesense

