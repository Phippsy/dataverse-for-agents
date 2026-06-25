# Dataverse Decision Engine

An interactive, single-page educational visualisation of a four-layer business architecture (Experience, Decision Strategy, Business Logic, Data) grounded in Searle's speech-act theory.

Live site: see GitHub Pages link in the repository sidebar.

## What's in here

- `index.html` - the entire app: HTML, CSS and vanilla JS in one file. No build step.
- `img/` - reference screenshots used while authoring.
- `taste-skill-main/` - vendored design-quality skill toolkit used during authoring (not deployed).

## Run locally

```sh
python3 -m http.server 8090
```

Then open <http://localhost:8090/index.html>.

## Three featured interactives

1. **Worked Example** - a 6-step scrollytelling walkthrough of a refund call from utterance to commitment to workflow cascade.
2. **Speech-act Classifier Playground** - 12 real utterances to guess-then-reveal inside the speech-act modal.
3. **References** - tabbed concept index plus a chronological reading list of the underlying philosophy and workflow research.
