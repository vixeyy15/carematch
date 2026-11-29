# CareMatch

**AI-powered healthcare navigation and provider matching**

Built for the Innovate India Hackathon 2026 (Healthcare & Medical Technology). Individual participation.

Live demo: (https://lighthearted-ganache-6cb545.netlify.app)

## The problem

Finding healthcare is not only about finding a doctor. It is about finding the right care. People lose time searching across websites and phone calls, and practical barriers such as distance, mobility, language, cost and appointment timing decide which option actually works for them. Many people also do not know which type of service they need.

## The solution

CareMatch lets a user describe what they need in plain language, for example:

> "I need a nearby specialist, preferably in the evening. I have limited mobility and want an affordable option."

CareMatch then:

1. **Understands** the request (service type, timing, location, mobility, budget, language)
2. **Classifies** the relevant healthcare service category
3. **Matches** it against available providers
4. **Ranks** them on service fit, distance, availability, cost and accessibility
5. **Navigates** the user with clear reasons for each match and directions

Ranking adapts to the person. If someone mentions limited mobility, accessibility becomes a priority and inaccessible clinics are penalised. If they mention a budget, cost counts for more.

## Safety

- CareMatch does **not** diagnose, prescribe or replace healthcare professionals.
- Emergency phrases (for example chest pain or difficulty breathing) show a 112 / 108 emergency message instead of search results.
- Every result explains why it was ranked, and users are told to confirm timings and fees with the provider.

## Features in this prototype

- Natural-language request understanding, shown back to the user as editable-looking chips
- Multi-factor scoring with weights that change based on the request
- Match score and a per-factor breakdown for each provider
- Reasons for and against each match
- Directions and map links
- Emergency detection
- Works on phone and desktop, with light and dark modes

## Tech stack

- HTML, CSS and JavaScript (single file, no framework)
- Rule-based natural-language parsing
- Weighted scoring and ranking algorithm
- Google Maps links for directions
- Hosted on Netlify

## Prototype limitations

- Provider names, fees, timings and distances are **fictional sample data**.
- Request understanding uses keyword rules, not a live language model.
- The user location is fixed to Connaught Place, Delhi for the demo.

## Future scope

- LLM-based understanding of free-form and multilingual requests, including voice
- Verified provider databases and APIs with real-time availability and wait times
- Maps and routing APIs for real travel time and accessibility-aware routes
- Care continuity for follow-up visits
- Dedicated emergency mode

## How to run

Download `index.html` and open it in any browser. No installation is needed.

## Author

Naincy Sagar
