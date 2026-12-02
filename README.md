# Darb Fares and Refunds Assistant

**Prepared by Manal Al-Shathri** 


## Repository Description

This AI-powered customer service assistant for Darb Transit using RAG, LLMs, and Function Calling. 


Darb is a bilingual chat assistant that answers questions in Arabic and English about metro and bus fares and discounts. It checks trip status using a route code and travel date. For delays or cancellations, it checks preliminary refund eligibility against predefined rules. Users can also request and confirm a demo complaint ticket through the chat interface.

## How It Works

- The assistant uses retrieval-augmented generation (RAG) to find relevant policy excerpts and cites the section IDs that support its answers.
- A LangChain agent uses a Groq model to answer questions and extract request details such as the route code, travel date, and type of issue.
- A Python function checks refund eligibility using trip data and policy conditions. If required information is missing, the assistant asks for clarification before determining eligibility.
- The project uses simulated data for training. Eligibility results and complaint tickets are for demonstration purposes.

## Requirements

- The project notebook, `Darb_Fares_Refunds_Capstone_Manal(1).ipynb`, and a Google Colab runtime.
- A valid Groq API key. The notebook uses the `openai/gpt-oss-20b` model.
- An internet connection to install dependencies, fetch lab files from the `SDAIAAcademy/ae-203` repository, and download the `sentence-transformers/LaBSE` embedding model. The notebook installs the required libraries, including LangChain, Chroma, and Gradio.

## How to Run

1. Open the project notebook in Google Colab.
2. Open **Secrets** in the sidebar, add your Groq API key as `GROQ_API_KEY`, and enable notebook access to the secret.
3. Run the setup and Groq connection cells, followed by the cells that build the assistant. Run them in order. You can skip the **Evaluation** section if you only want to try the chat interface.
4. Run the **Chat Interface** cells and open the Gradio link displayed by the final cell. The link is temporary and public. Use the sample prompts and avoid entering personal information.

## Sample Prompts

- Is there a student discount?
- What was the status of route M2 on 2026-11-01?
- Am I eligible for a refund for a delay on route M2 on 2026-11-01? The delay was not announced in advance.

## Project Evaluation

The notebook tests the Python refund rules across 15 cases. It then compares the assistant's responses with reference answers using two retrieval settings: two policy excerpts and four policy excerpts. It also checks whether the responses include the required policy section IDs. After running the evaluation, review the comparison in `evaluation_comparison.csv`.


This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.
: 
https://github.com/SDAIAAcademy

