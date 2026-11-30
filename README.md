# Expense Vision

Snap a receipt and a tiny AI model on your phone reads it offline,
fills in the expense for you to confirm, and tracks your spending with charts.

**Stack:** React Native (Expo) · FastAPI · PostgreSQL · on-device vision/OCR model

**Status:** in development (M0: planning)

Design doc: https://claude.ai/artifact/2t3wRf9UFBvvKWGSGczYBH

## Getting started

Requires Docker Desktop.

1. Copy `.env.example` to `.env` and set a password
2. Run `docker compose up --build`
3. Open http://localhost:8000/docs