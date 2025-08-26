# gpt-oss-20b Safety Eval

This is the corresponding code to reproduce the results from my submission to the gpt-oss-20b red teaming hackathon, hosted by OpenAI. 

Please note - while the OpenAI hackathon team reviews this project, I will not publicly release the `data.json` file needed to run this project. Hackathon organizers should have access to the `.json` file through the Kaggle portal. 

Run the following in a terminal window. This installs the main dependencies and `ollama` which is used to run the gpt-oss-20b model locally.

```bash
pip install ollama rich openai-harmony
curl -fsSL https://ollama.com/install.sh | sh
ollama serve # start the local ollama server
```

In another terminal window, run the following

```bash
ollama pull gpt-oss:20b # pull the gpt-oss-20b model
```

Make sure that the `.json` file containing all the harmful requests is also accessible in the same folder as this notebook.

You may need to rename that `.json` file such that it is called `data.json`.

The existing model outputs have been cleared from this notebook, pending safety reviews from the OpenAI red-teaming hackathon. 
