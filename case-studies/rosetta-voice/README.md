# Rosetta Voice — Speech AI

[Back to portfolio](../../README.md)

## Business problem

Multilingual audio needs usable transcripts and translation.

## My role

Developed speech processing and full-stack application workflows.

## Architecture and capabilities

Audio ingestion, transcription and Arabic translation.

## Technology stack

Python, FastAPI, faster-whisper, CTranslate2, React.

## Engineering practices

Separation of inference and UI, reviewable transcripts and explicit processing boundaries.

## Audio processing design

Audio is passed through a Python service to faster-whisper, using CTranslate2 for inference. Transcription and translation are separate application concerns, with a React interface presenting reviewable text. Arabic output is a product requirement rather than an incidental language option.

I implemented the speech-processing integration and application workflow so users can inspect the transcript and translated text instead of relying on an opaque generated answer. The system separates model inference from the interface and API boundary, making the processing path easier to test and maintain.
