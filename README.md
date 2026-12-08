# Final Project: Emotion Detector

**Project Name:** Emotion Detector (`oaqjp-final-project-emb-ai`)

## Overview

An AI-based web application using Python, Flask, and the IBM Watson NLP Emotion Predict service to analyze user-provided text and identify emotional scores (`anger`, `disgust`, `fear`, `joy`, `sadness`) along with the dominant emotion.

## Structure

- `EmotionDetection/` — Packaged module implementing `emotion_detector` via Watson NLP with formatted output and HTTP 400 error handling.
- `test_emotion_detection.py` — Unit tests covering all five emotion categories.
- `server.py` — Flask web deployment with `/` and `/emotionDetector` routes and blank-input error handling.
- `templates/index.html` & `static/mywebscript.js` — Frontend interface.
