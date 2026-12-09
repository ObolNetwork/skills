---
type: llm
weight: 1
---

The response compares the lock's withdrawal address (and fee recipient) with 0xB9D7934878B5FB9610B3fE8A5e441e8fad7E293f
and checks that the validators do not already exist or have deposits (e.g. `obol_deposit_status`), and, if the
withdrawal address is a contract, its state and owner (e.g. `obol_ovm_state`). It never asks for private keys,
mnemonics or keystore passwords.
