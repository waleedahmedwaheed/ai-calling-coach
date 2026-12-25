# AI Calling Coach

AI calling coach starter for live call scripts, objection handling, and post-call feedback.

Built around a common real-world pattern: assist agents during sales, support, or outreach calls.

## Features

- Suggested next response
- Objection handling hints
- Call scorecard
- Post-call summary stub

## Project layout

```text
src/
  coach.py       # coaching loop demo
requirements.txt
```

## Quick start

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python -m src.coach
```

## Coaching loop

1. Capture current call context  
2. Suggest a response or question  
3. Track objections and outcomes  
4. Produce a short after-call review  

## Roadmap

- [ ] Live transcript ingest
- [ ] Playbook library by industry
- [ ] CRM note export
- [ ] Team leaderboard metrics

## License

MIT
