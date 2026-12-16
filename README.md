# Velocity API

Use [https://api.vty.dev](https://api.vty.dev). That is Velocity's API, and it is the one your editor, Desktop, and console worker should talk to.

You can run your own API instead. It has to speak the same contract, and every client has to be pointed at it on purpose. A custom API does not get Velocity's workers. You bring the broker and the console that claims jobs.

This repository is the public contract and the setup notes. It does not include the broker program.

## Start here

- [Use Velocity's API](docs/using-velocity.md)
- [Run your own](docs/your-own-api.md)
- [Contract](docs/contract.md)

## What the API is

The API is a queue. An editor submits a job and attaches a save. A velocity-engine worker on a jailbroken PS5 claims that job, does the decrypt or encrypt on the console, and posts the result. The API does not decrypt the save itself, and it does not keep a copy as a vault.

Pairing keys work the same way. The API queues the handshake. A console worker derives the keys and posts them back.
