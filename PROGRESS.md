# TripAI progress checklist

- [x] Phase 0 - ZIP analysis (5 pickles: TF-IDF + NearestNeighbors recommenders; no price models)
- [x] Phase 1 - Backend: FastAPI, MongoDB (PyMongo), JWT auth, ML service, corruption filtering, recommendations, budget, itinerary, PDF, 22 pytest tests
- [x] Phase 2 - Frontend: React + Vite + Tailwind, 12 pages, boarding-pass UI, Recharts budget charts
- [x] Phase 3 - Integration: 29 end-to-end checks using the exact payloads the UI sends; CORS verified; PDF rendered and inspected
- [x] Phase 4 - README, .env.example, .gitignore, requirements, render.yaml, vercel.json
- [ ] NOT verified in the build sandbox: a real MongoDB server (tests use mongomock) and clicking through the UI in a real browser
