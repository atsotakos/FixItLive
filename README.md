FixItLive guides users through a machine assessment:

1. Introduction to the app.
2. Optional account details by email, Google sign-in option, or guest access.
3. Machine make/model and problem description.
4. Plain-language, ranked possible causes and four symptom-specific follow-up questions for the selected machine issue.
5. A summary page with the machine, reported symptoms, follow-up answers, and updated ranking after the questions are complete.

The searchable model picker includes examples across household appliances, HVAC, vehicles, outdoor equipment, workshop tools, and electronics. Users can enter any make and model; for unrecognized machine types, they can select a category so the illustration matches. English and Greek language preferences are available from the header.

## Run locally

This is a static front-end demo and does not require an API key, AI service, or local model. The optional machine-identification demo uses local keyword checks and catalog examples only; it is not AI and makes no network requests.

Start the app with the **Launch FixItLive app** task in VS Code, or run `python3 -m http.server 4173 --bind 0.0.0.0` and open `http://localhost:4173`.

The diagnostic rankings are illustrative examples based on built-in symptom patterns, not model-specific predictions or confirmed diagnoses. A displayed 95% score is only a demo estimate and is not real diagnostic certainty; if available answers do not reach that score, the app says so and still shows a summary. Machine-identification demo suggestions are based on local keywords and catalog examples; check the machine type and model before continuing. Attachments remain in the browser and are not analyzed. Account details are not saved or sent, guest assessments are not linked to an account, and Google sign-in is not connected. Illustrations are category guides, not exact product photos.
