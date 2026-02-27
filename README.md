# Final Project

## Emotion Detector

An AI-based web application for detecting emotions in text using the Watson NLP library.

## Project Overview

This Final Project uses IBM Watson NLP to analyze text and detect the following emotions:
- **Anger**
- **Disgust**
- **Fear**
- **Joy**
- **Sadness**

The application also identifies the **dominant emotion** in the provided text.

## Project Structure

```
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── templates/
│   └── index.html
├── server.py
├── test_emotion_detection.py
└── README.md
```

## Tasks Completed

| Task | Description |
|------|-------------|
| Task 1 | Cloned the project repository |
| Task 2 | Created emotion detection application using Watson NLP |
| Task 3 | Formatted the output of the application |
| Task 4 | Packaged the application as EmotionDetection |
| Task 5 | Ran unit tests on the application |
| Task 6 | Web deployment using Flask |
| Task 7 | Incorporated error handling |
| Task 8 | Ran static code analysis (pylint score: 10/10) |

## How to Run

### Install dependencies
```bash
pip install flask requests pylint
```

### Start the Flask server
```bash
python server.py
```

### Run unit tests
```bash
python -m unittest test_emotion_detection.py -v
```

### Run static code analysis
```bash
pylint server.py
```

## Example Output

**Input:** `"I am so happy today!"`

**Output:**
```
For the given statement, the system response is 'anger': 0.006, 'disgust': 0.002,
'fear': 0.009, 'joy': 0.954 and 'sadness': 0.012. The dominant emotion is joy.
```

## Error Handling

- **Blank input**: Returns "Invalid text! Please try again."
- **Status 400 from Watson API**: Returns `None` for all emotion fields and dominant emotion.

## Technologies Used

- Python 3
- Flask
- IBM Watson NLP
- Requests
- Pylint
