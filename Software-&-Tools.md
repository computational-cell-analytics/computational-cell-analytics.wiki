# General Purpose Tools & Software

## Linux, Shell etc.

- tmux, screen
- ssh

## git

Personal Access Token (PAT): https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

storing credentials: `git config --global credential.helper store`
For more secure mehthods: https://stackoverflow.com/questions/35942754/how-can-i-save-username-and-password-in-git

## Editors & IDEs

We mostly use python and we recommend to use the [VSCode](https://code.visualstudio.com/) IDE to write python programs. It has great [basic](https://code.visualstudio.com/docs/introvideos/basics) and [starter guide tutorials](https://code.visualstudio.com/docs/getstarted/getting-started) and is open-source with a wide community support.

For other languages I would also recommend the IDEs from jetbrains: [CLion](https://www.jetbrains.com/clion/) for C++ and [intelliJ](https://www.jetbrains.com/idea/) for Java. Another good choice for your IDE is [PyCharm](https://www.jetbrains.com/pycharm/). It has [a good tutorial](https://www.jetbrains.com/help/pycharm/quick-start-guide.html) and you can also [apply for an educational license](https://www.jetbrains.com/community/education/#students) to use the advanced features of the pro version for free. If you prefer a more barebones and customizable editor, [vim](https://www.vim.org/) is probably your tool of choice; it's also the editor I use, but unless you have some experience with it already I would always recommend to use an IDE!

Since we will mainly use the university cluster for development it helps a lot to set up your IDE for remote development:
- [Remote development in VSCode](https://code.visualstudio.com/docs/remote/ssh) 
- [Remote development in PyCharm](https://www.jetbrains.com/help/pycharm/remote-development-starting-page.html)

## Jupyter Notebook

[jupyter notebook](https://jupyter.org/) offers a convenient solution to run python code in an interactive fashion in the browser. It is especially well suited for data exploration or prototyping. You can either run jupyter notebooks on your local machine, use [google colab](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#google-colab), which offers a free GPU for Deep Learning applications, or [on computational resources offered by the Uni](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Computational-Resources#jupyter--gui).

Notebooks are a great tool, however they introduce new challenges w.r.t. code organization, version control and code review. To deal with these challenges, you should follow these best practices:

Keep all your notebooks in git. This is easy when you run notebooks on your local machine or the Uni cluster. In google colab you can do this by opening the notebook from colab (see the screenshot below). If you do this, you can then also directly commit changes in the notbook you have made in colab via `File->Save a copy in github`.
![image](https://user-images.githubusercontent.com/4263537/187942151-682e9a04-4313-4e71-b311-84240b23be3e.png)

Refactor code that can be reused to `.py` files and import them in your notebook(s). If you work locally or on the cluster, you can do this by having `.py` files that are in your python path (or your own python library in your environment) and saving the relevant functions or classes there. If you're working in colab the best way to sync refactored code is to have it on github and use git to sync (you can run git commands on colab by running a cell with `!git ...`).

# Image Analysis Software

Data analysis for microscopy images is often done by biologists or other researchers that don't have much computational expertise. Hence, it is important to implement and provide analysis methods in easy to install tools that can be used in a "point and click" manner, i.e. with a graphical user interface and without the need for scripting.
There are many such tools for different domains / applications in microscopy analysis; we will focus on the three most relevant tools for our purposes here. To explore other tools, check out the [image.sc forum](https://forum.image.sc/), which is the main place for discussions in the microscopy image analysis community.

## Fiji / ImageJ

[Fiji](https://fiji.sc/) is the most widely used tool for microscopy image analysis. It is java based and is build on top of ImageJ, but extends it with a well maintained plugin system that enables developers to publish their analysis tools and algorithms so that they can be easily accessed by users.
However, the fact that Fiji is java based makes it difficult to integrate deep learning based approaches, which are mostly used via python libraries such as pytorch or tensorflow. This problem has recently been addressed for inference, for example by [DeepImageJ](https://deepimagej.github.io/deepimagej/), which is also compatible with the biomiage.io modelzoo (see below). However, for training it is still an unsolved issue.

### BigDataViewer & MoBIE

TODO

## Ilastik

[Ilastik](https://www.ilastik.org/) is a python based tool that is mainly focused on delivering machine learning based solutions for [semantic segmentation](https://www.ilastik.org/documentation/pixelclassification/pixelclassification), [foreground based instance segmentation](https://www.ilastik.org/documentation/objects/objects), [boundary based instance segmentation](https://www.ilastik.org/documentation/multicut/multicut) and [tracking](https://www.ilastik.org/documentation/tracking/tracking).
The key idea behind ilastik is to enable users to interactively train the machine learning classifier on their data.

### Neural Network Workflow & BioImage.IO

Interactive training of neural networks is much more challenging compared to shallow learning based approaches due to the requirement for much more data and much longer training times. For this reason ilastik currently only supports [a neural network inference workflow](https://www.ilastik.org/documentation/nn/nn), that can use pre-trained models from the [BioImage.IO modelzoo](https://bioimage.io/#/). 
In the future, the goal is to also implement [Domain Adaptation based workflows](https://github.com/computational-cell-analytics/computational-cell-analytics/wiki/Fundamentals:-Image-Analysis-for-Microscopy#domain-adaptation), e.g. based on Shallow2Deep, to enable efficient fine-tuning of models for the user data.

## Napari

The goal of [napari](https://napari.org/stable/) is to become a general purpose tool for image analysis, similar to Fiji (see above). Napari is python based, which makes it much easier to integrate deep learning based methods. It also contains a plugin system and the available plugins are published on [napari hub](https://www.napari-hub.org/).

Furthermore, napari can be used as a library in python and is very useful for any visualisation purposes because it is a very versatile and easy to use visualisation tool, which has been sorely lacking in the python ecosystem.

## Coding Agents

### Claude Code
Installing Claude Code using the CLI install script as stated on [Claude Quickstart](https://code.claude.com/docs/en/quickstart). To connect via an account that is linked to a subscription, you need to be added to the Team account. Run `claude` in the terminal (on the cluster on a compute node with internet connection), then select theme, and log in via account. 
Next, you need to verify your account via the internet browser and may also copy a specific verification code to claude. 
Remember to run `claude` always on a compute node with internet connection on the cluster!

### Open Source Coding Agents
One of the most popular open source coding agents is [opencode](https://opencode.ai/) (use `curl` installation instructions provided on website). 
To connect the agent to a provider that hosts models e.g. Anthropic, Google, OpenAI or GWDG, you will need an API key.
GWDG also provides different models via an API. You can get API keys to use these open weights models via its [SAIA service](https://docs.hpc.gwdg.de/services/ai-services/saia/index.html), the application for the API key is organised via the [KISSKI Webside](https://kisski.gwdg.de/en/leistungen/2-02-llm-service). SAIA-GWDG API keys only last for a certain amount of time, but they can be "regenerated" at the [saia-dashboard site](https://saia.gwdg.de/dashboard). A list of currently available models and how to get an API key for SAIA is described on the website.
You will need to configure the API key and the models on first launch of opencode.
1. Install OpenCode via `curl` [OpenCode Download](https://opencode.ai/)
2. Create config file as `~/.config/opencode/opencode.json` and copy the following content:
```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "saia-gwdg": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://chat-ai.academiccloud.de/v1",
        "apiKey": "YOUR_API_KEY_HERE"
      },
      "models": {
        "qwen3-coder-30b-a3b-instruct": {},
        "devstral-2-123b-instruct-2512": {},
        "qwen3-235b-a22b": {},
        "qwen3.5-122b-a10b": {},
        "qwen3.5-35b-a3b": {},
        "qwen3.5-397b-a17b": {},
        "mistral-large-3-675b-instruct-2512": {},
        "openai-gpt-oss-120b": {}
      }
    }
  }
}
```
Don't forget to insert your personal API key. The models may need to be updated if they're changed by the GWDG (see [model list here](https://docs.hpc.gwdg.de/services/ai-services/saia/index.html#api-model-names).

Alternate setup see here with plugin that automatically pulls model list from GWDG (SAIA):
  - [Install Instruction (manual)](https://gist.github.com/lufre1/71f2d9f1ac8d92db6dc6e866989bbc78)
  - [Auto-install script (linux)](https://github.com/lufre1/opencode-extras/tree/main)

3. Run `opencode`.
4. Check with `/connect` whether the `said-gwdg` service (last entry of Other, you have to scroll down) is selected. `OpenCode Zen` is also activated by default, providing some models with limited usage tokens. Run `/models` to switch the underlying model.

## Data Formats

TODO

### Bioformats

### Tif

### HDF5

### N5, Zarr & OME-Zarr

