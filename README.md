# Lumenfall — Echoes of the Wild

A small open-world exploration game built for the make.fun Open World Game bounty. Wander a hand-authored valley, collect Lumen shards, clear shadow wisps with a light pulse, and restore the northern beacon.

## Play locally

Node.js 22.18 or newer is required by the competition kit.

```powershell
node serve.ts --port 8091
# open http://localhost:8091
```

WASD or arrow keys move, Shift sprints, Space sends a light pulse, and P pauses. The page is fully offline and uses a seeded world so screenshot scenes are repeatable.

## Build the dossier

```powershell
$env:MAKEFUN_OUTPUT_DIR = "./out"
node main.ts
```
