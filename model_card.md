# Model Card: Healthcare AI Assistant

## 1. Model Details

Project Name: Healthcare AI Assistant

Base Language Model: google/flan-t5-small

Model Type: Pretrained Sequence-to-Sequence Language Model

Architecture: RAG (Retrieval-Augmented Generation)

Embedding Model: Sentence Transformers

Vector Database: FAISS

Interface: Gradio

## 2. Intended Use

The system is designed to provide general healthcare
information related to diabetes, hypertension, heart health,
healthy diet, physical activity and hydration.

It is developed for educational and demonstration purposes.

## 3. Model Development

The project integrates a pretrained FLAN-T5 Small model
with a healthcare knowledge base.

Sentence Transformers generate document embeddings.
FAISS retrieves relevant information based on user questions.
The retrieved context is passed to FLAN-T5 Small to generate
answers.

Predefined answers are used for selected common questions.
Rule-based keyword checks handle selected emergency and
out-of-scope questions.

No fine-tuning was performed.

## 4. Evaluation

A manually created dataset of 100 questions was used.

Evaluation includes:
- Information retrieval performance
- Emergency keyword detection
- Emergency policy handling
- Out-of-scope question rejection

Selected safety test results:
- Actual emergency detection: 5/5
- Emergency policy handling: 5/5
- Out-of-scope rejection: 10/10

These results apply only to the selected test questions
and do not establish clinical safety.

## 5. Limitations

- The knowledge base covers limited healthcare topics.
- Generated answers may be incomplete or inaccurate.
- Keyword-based emergency detection may miss unfamiliar
  descriptions of emergency symptoms.
- The system is not clinically validated.
- The system cannot diagnose diseases or prescribe medicines.
- It should not replace qualified healthcare professionals.

## 6. Ethical and Safety Considerations

Users should seek immediate professional medical assistance
during emergencies.

The assistant is intended only for general healthcare
information and educational demonstrations.

## 7. Disclaimer

This project is not a medical device and must not be used
as a substitute for professional medical advice, diagnosis
or treatment.