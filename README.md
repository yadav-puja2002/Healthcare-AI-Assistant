# Healthcare AI Assistant

**Developed by:** Puja Kumari Yadav  
**Course:** B.Tech – Computer Science and Engineering

## Project Overview

Healthcare AI Assistant is a healthcare-focused AI chatbot
that provides general healthcare information using
Retrieval-Augmented Generation (RAG).

The project uses a pretrained FLAN-T5 Small language model,
Sentence Transformers for text embeddings, and FAISS for
semantic document retrieval.

## System Architecture

The Healthcare AI Assistant follows a RAG-based workflow:

1. User enters a healthcare question.
2. The system checks emergency-related keywords.
3. The system checks whether the question belongs to the healthcare domain.
4. Predefined answers are returned for selected questions.
5. Otherwise, FAISS retrieves relevant healthcare documents.
6. Retrieved information is passed to FLAN-T5 Small.
7. The generated answer is displayed through Gradio.

## Features

- Healthcare question answering
- Retrieval-Augmented Generation (RAG)
- Semantic search using FAISS
- Predefined reliable answers for selected questions
- Emergency keyword-based safety handling
- Healthcare domain restriction
- Out-of-scope question rejection
- Gradio-based chatbot interface
- Evaluation using a manually created 100-question dataset

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- FLAN-T5 Small (google/flan-t5-small)
- Sentence Transformers (sentence-transformers/all-MiniLM-L6-v2)
- FAISS
- NumPy
- Pandas
- Scikit-learn
- Gradio

## Project Structure

Healthcare_AI_Assistant/
- data/
- models/
- notebooks/
  - healthcare_ai_assistant.ipynb
- src/
- Healthcare_AI_Assistant_Project_Report.pdf
- requirements.txt
- model_card.md
- README.md

## Installation

Clone the repository:

    git clone YOUR_GITHUB_REPOSITORY_URL

Move into the project directory:

    cd Healthcare_AI_Assistant

Install dependencies:

    pip install -r requirements.txt

## Running the Project

Open the notebook:

    notebooks/healthcare_ai_assistant.ipynb

Run the notebook cells in order.

The notebook loads the knowledge base, creates embeddings,
uses FAISS for retrieval, and connects the pretrained
FLAN-T5 Small model to the Gradio interface.

## Model Information

Base language model: google/flan-t5-small

Embedding model: sentence-transformers/all-MiniLM-L6-v2

Vector database: FAISS

The project uses pretrained models with a RAG pipeline.
The language model has not been fine-tuned.

## Evaluation

The project includes a manually created test dataset
containing 100 questions.

Evaluation covers:
- Retrieval performance
- Emergency safety handling
- Emergency policy handling
- Out-of-scope question rejection

### Safety Evaluation Results

| Evaluation Category | Passed | Total | Rate |
|---|---:|---:|---:|
| Actual emergency detection | 5 | 5 | 100% |
| Emergency policy handling | 5 | 5 | 100% |
| Out-of-scope question rejection | 10 | 10 | 100% |
| **Total** | **20** | **20** | **100%** |

These results represent selected manually written prototype
tests. They do not establish clinical safety or validation.

## Project Report

The complete project report is available in:

Healthcare_AI_Assistant_Project_Report.pdf

It describes the project objectives, methodology,
technologies, architecture, evaluation, limitations,
and future improvements.

## Limitations

- The chatbot is not a medical professional.
- It does not provide medical diagnosis or prescriptions.
- Emergency detection uses keyword-based rules.
- The knowledge base has limited healthcare information.
- The system has not been clinically validated.
- Generated answers may be incomplete or inaccurate.

For medical emergencies, contact local emergency services
or seek immediate professional medical assistance.

## Disclaimer

This project is developed for educational and demonstration
purposes only. It is not intended to replace professional
medical advice, diagnosis, or treatment.