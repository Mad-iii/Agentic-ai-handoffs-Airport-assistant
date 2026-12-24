# Airport Assistant: Agent Handoffs

> A travel assistant made of three AI agents. One greets the user and hands the conversation to the right specialist.

![Python](https://img.shields.io/badge/python-3.13+-3776AB?logo=python&logoColor=white) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## How it works

```mermaid
flowchart TD
    U[User question] --> T[Travel_Assistant<br/>triage agent]
    T -- new booking --> B[Booking_Agent]
    T -- refund or cancellation --> R[Refund_Agent]
    T -- general question --> D[Answers directly]
    B --> F[[get_available_flights]]
    R --> C[[check_refund_eligibility]]
```

| Agent | Job | Tool |
| --- | --- | --- |
| `Travel_Assistant` | Understands the request and hands it over | None |
| `Booking_Agent` | Collects trip details and shows flights | `get_available_flights` |
| `Refund_Agent` | Asks for the booking reference and explains the outcome | `check_refund_eligibility` |

## Tech stack

Python, OpenAI Agents SDK, Groq

## Getting started

```bash
git clone https://github.com/Mad-iii/Agentic-ai-handoffs-Airport-assistant.git
cd Agentic-ai-handoffs-Airport-assistant
pip install -r requirements.txt
echo "GROQ_API_KEY=your_key" > .env
python handsoffsample.py
```

Booking references to try: `ABC123` (refundable), `DEF456` (not refundable), `GHI789` (partial refund).

## Notes

- Flights and refund rules are sample data in the code, not a real airline system.
- The model is set to `llama-3.3-70b-versatile`. If Groq no longer serves it, change that line to a current model ID.

## License

MIT. See [LICENSE](LICENSE).
