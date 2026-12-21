# Venice API notebooks

Runnable Google Colab notebooks for the [Venice API](https://docs.venice.ai) tutorials. Each notebook runs one tutorial from the Venice docs, top to bottom. The tutorial explains why each step works the way it does.

| Notebook | What it builds | Tutorial | Run |
|---|---|---|---|
| [`article-narration.ipynb`](article-narration.ipynb) | Turns a web article into one narrated audio file with text-to-speech | [Narrating Articles with Text-to-Speech](https://docs.venice.ai/guides/media/article-narration) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/veniceai/notebooks/blob/main/article-narration.ipynb) |
| [`audio-research-notebook.ipynb`](audio-research-notebook.ipynb) | Adds sources, answers questions with citations, and renders a two-host audio overview | [Building an Audio Research Notebook](https://docs.venice.ai/learn/audio-research-notebook) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/veniceai/notebooks/blob/main/audio-research-notebook.ipynb) |
| [`wallet-budget-agent.ipynb`](wallet-budget-agent.ipynb) | Pays for inference with a wallet signature instead of an API key, under a spending cap | [Giving an Agent a Wallet and a Budget](https://docs.venice.ai/learn/wallet-budget-agent) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/veniceai/notebooks/blob/main/wallet-budget-agent.ipynb) |

## What you need

The first code cell in each notebook installs its own packages, so a fresh Colab runtime is all you need to start.

**Narration and audio research** need a Venice API key, which you can [create in your Venice settings](https://docs.venice.ai/guides/getting-started/generating-api-key). In Colab, open the key icon in the sidebar and add a secret named `VENICE_API_KEY`. The key then stays out of the notebook when you share it. If there is no secret, the notebook reads `VENICE_API_KEY` from the environment and then asks for the key, which it keeps in memory only. A full run of either notebook uses a small amount of credit: about six minutes of synthesized speech, plus a scrape and one or two chat completions.

The audio research notebook has an optional cell that uploads a PDF from your computer. That cell works only in Colab, and you can skip it.

**The wallet notebook needs no API key and no funded wallet.** Without a wallet it creates a disposable address, signs in with it, reads a zero balance, and stops at the payment wall. Every step except the payment itself is real. To spend real money, add a secret named `WALLET_KEY` that holds the private key of a wallet with at least 5 USDC on Base, the smallest top-up Venice accepts. Then uncomment the `top_up()` call.

The notebooks also run in local Jupyter with Python 3: set the same environment variables instead of Colab secrets.
