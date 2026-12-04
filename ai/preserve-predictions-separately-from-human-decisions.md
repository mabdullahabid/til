# Preserve Predictions Separately from Human Decisions

If a human corrects a suggested label and you overwrite the suggestion, you lose the evidence needed to measure it. Store the original prediction and the human’s final choice separately. Use `None` for an abstention, not for a wrong guess.

```python
# One row per reviewed item: (original prediction, final choice).
rows = [("billing", "billing"), ("support", "billing"), (None, "support")]

guesses = [(predicted, chosen) for predicted, chosen in rows
           if predicted is not None]
agreed = sum(predicted == chosen for predicted, chosen in guesses)

coverage = len(guesses) / len(rows) if rows else None
agreement = agreed / len(guesses) if guesses else None

assert coverage == 2 / 3
assert agreement == 1 / 2
```

Coverage answers “how often did the model guess?” Agreement answers “when it guessed, how often did the human choose the same label?” The abstention lowers coverage but does not count as a wrong guess. Use the same stated review population for both metrics, and calculate them separately for each prediction target. A human’s final choice is useful feedback, not independent ground truth.
