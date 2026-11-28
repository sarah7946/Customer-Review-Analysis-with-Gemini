Customer Review Analysis with Gemini
About the Project
This repository contains an automated n8n workflow designed to streamline the analysis of customer feedback. By utilizing Gemini AI, the workflow analyzes sentiments, categories, and generates summaries for each review.

Features
Sentiment Analysis: Identifies whether a review is Positive, Neutral, or Negative.

Categorization: Automatically assigns a category to the feedback (e.g., Product Quality, Customer Service).

Conditional Filtering: Flags negative reviews or low ratings.

Google Sheets Integration: Exports the processed and categorized data into dedicated Google Sheets tabs for separate handling.

How It Works
Fetches customer reviews from a Google Sheet.

Processes each review using the Gemini AI model.

Applies a filter to route the reviews.

Saves negative reviews to a "Negative Reviews" tab and positive/neutral reviews to a "Positive & Neutral Reviews" tab.
