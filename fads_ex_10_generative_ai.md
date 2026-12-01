# Fundamentals of Agro-Environmental Data Science

# Exercise 10 - Generative AI

This exercise is a very brief introduction on the use of LLMs in data science.

> An exercise submission via Moodle is required once completed. You should submit 
a markdown file with your responses. The deadline for submissions is **11th December 2026**.

## Introduction

In the class about Generative AI and LLMs we had a very high-level and generic introduction
to LLMs, including its architecture, tokenization, embeddings. We explores the steps 
of its training, the model evaluation and also understood the importance of some model
parameters like temperature. We also discussed hallucinations and how to anchor model 
responses in provided documentation, by grounding and RAG. 

## Description of the exercise

The exercise was generated with simulated content, it should not be used as reference for any application of data science to the domains of application.


In this exercise you will: 
1. Understand **Tokenization** (how text is split into sub-word tokens and mapped to IDs before entering the model).
2. Experiment with **Inference Parameters** (`temperature`) to see how randomness affects outputs.
3. Perform **Structured Data Extraction**—turning unstructured agro-environmental field notes into clean JSON and a `pandas` DataFrame.
4. Observe **Hallucinations** and prevent them using **Grounding** (providing context).

For the exercise we will use the open-weights model **`Qwen/Qwen2.5-1.5B-Instruct`** via Hugging Face `transformers`. This model can be run locally in your machine.  

In this case, we will run the exercise with a Jupyter Notebook, using an instance of Google colab.

## 1. Open a session on Google Colab

- Go to [https://colab.research.google.com](https://colab.research.google.com). Make sure to login with your ULisboa account (@edu.ulisboa.pt), the same you use to login to Moodle.

- Select **Upload notebook**

- Select as source **Gitub**, and paste the following link to the notebook: [https://github.com/isa-ulisboa/greends-fads-jupyter/blob/main/example04-llm/example-generative-ai-llms-colab-qwen.ipynb](https://github.com/isa-ulisboa/greends-fads-jupyter/blob/main/example04-llm/example-generative-ai-llms-colab-qwen.ipynb). Press enter.

## 2. Execute the notebook

- make sure to open a T4 GPU instance by selecting the menu Runtime --> Change runtime type --> T4 GPU
- Execute cells in order. As you recall, cells of a Jupyter Notebook needs to be executed in order. 
- Read carefully the explanation of the steps in the experiment and the outputs of each code cell run.


## 3. Prepare report and submit

- Section 5 of the notebook contains four questions to answer in your report. This should be written in Markdown and submitted to Moodle.

> Upload your report with results to this exercise in markdown format to Moodle's [Exercise 10 submission](https://elearning.ulisboa.pt/mod/assign/view.php?id=664090).








