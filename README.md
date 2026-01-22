# Retail Feedback Analyzer

## Feedback Sentiment Pipeline

A minimal, self-contained NLP pipeline for processing structured customer feedback, extracting fields, running sentiment analysis with **Stanford CoreNLP**, and generating a complete analytical report.

The application reads raw feedback entries from a text file, analyzes each comment, and produces a structured summary including sentiment distribution, department-level insights, and detailed per-entry results.

---

## Features

- Parse structured customer feedback entries  
- Extract:
  - Feedback ID  
  - Customer name  
  - Department  
  - Date  
  - Comment  
- Perform sentiment analysis using Stanford CoreNLP  
- Aggregate sentiment across multiple sentences  
- Generate a clean Markdown-friendly report with:
  - Summary statistics  
  - Sentiment distribution  
  - Department-level breakdown  
  - Detailed feedback entries  

---

## How It Works

The pipeline follows these steps:

1. Load the feedback file (`store_feedback.txt`)
2. Split entries using the `Feedback #` marker
3. Extract structured fields using regex patterns
4. Run Stanford CoreNLP with the following annotators:
   - `tokenize`
   - `ssplit`
   - `pos`
   - `lemma`
   - `parse`
   - `sentiment`
5. Compute overall sentiment using a majority vote across sentences
6. Write the analysis results to `sentiment_feedback_output.txt`

---

## Project Structure

```text
src/
└── main/
    └── java/
        └── com/retailstore/feedback/
            ├── SentimentAnalyzer.java
            └── FeedbackEntry (inner class)

store_feedback.txt
sentiment_feedback_output.txt   (generated)
pom.xml
```

---

## Requirements

- Java 21  
- Maven 3.8+  
- ~500 MB free disk space (CoreNLP models are large)

All dependencies are bundled into a single runnable JAR using the **Maven Shade Plugin**.

---

## Build

```bash
mvn clean package
```

This produces a fat JAR at:

```text
target/customer-service-platform-1.0-SNAPSHOT.jar
```

---

## Run

```bash
java -jar target/customer-service-platform-1.0-SNAPSHOT.jar
```

The application expects the input file:

```text
store_feedback.txt
```

to be present in the working directory.

After processing, the following output file is generated:

```text
sentiment_feedback_output.txt
```

---

## Input Format

Each feedback entry must follow this structure:

```text
Feedback #1
Customer: John Doe
Department: Electronics
Date: 2024-01-10
Comment: The service was excellent and fast.
```

Entries are separated by the `Feedback #` marker.

---

## Output

The generated report includes:

- Total number of feedback entries  
- Sentiment distribution (counts and percentages)  
- Department-level sentiment analysis  
- Full detailed entries with computed sentiment labels  

---

## Why Stanford CoreNLP

This project uses Stanford CoreNLP for:

- Deterministic and explainable NLP  
- Sentence-level sentiment classification  
- Rich syntactic and linguistic features  

This is **not** an LLM-based solution — it relies on classical NLP models with statistical inference.

---

## Future Enhancements

- Add Named Entity Recognition (NER)  
- Detect urgency, frustration, or escalation signals  
- Export results as JSON or CSV  
- Replace CoreNLP with a lightweight transformer model  
- Expose the pipeline through a REST API  
