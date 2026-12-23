# AI-Learning

Notebook graveyard from my AI learning journey — mostly fast.ai, Udacity's deep
learning foundation course, and AWS DeepRacer work, 2020–2021. Rough by design:
these are the working files, not polished tutorials.

## What's in here

- **DCGAN.ipynb / DCGAN_Credit_Card_Data.ipynb** — a GAN trained to generate
  synthetic tabular data (credit-card-fraud style), before "tabular GANs" were
  a proper field.
- **reward_waypoints.py** — the DeepRacer reward function that ended up driving
  my race-line work (see deepracer-k1999-race-lines).
- **GCPDeepracerSetup.sh** — scripts standing up a self-hosted DeepRacer
  training rig on a GCP GPU VM (Docker compose, S3 bucket creation, auto-shutdown
  so I didn't torch the credit card).
- **udacity/** — the Udacity DL course notebooks (notmnist → word2vec → LSTM).
- **Neural Network Math.ipynb / Cross_Validation_Example.ipynb** — back-to-basics
  exercises from before this lot.

## Honest status

Untouched since 2021. API calls and library versions will be stale; treat as a
record of the learning process rather than something to run. The DeepRacer parts
live on in the race-lines repo.
