# SatyadarshI Exam Trust Console

SatyadarshI is a real-time examination trust prototype built from the blueprint in `SatyadarshI_Blueprint.docx`.

It ships the core loop:

- live proctoring telemetry over WebSocket
- invigilator dashboard with sliding-window anomaly scoring
- explainable rubric grading for subjective answers
- bias-audit flags for grade review
- threshold credential issuance and public verification
- India education context refreshed from the public World Bank Indicators API, with local fallback data

## Run Locally

```powershell
npm install
npm run dev
```

Open `http://127.0.0.1:5173`.

The API runs on `http://127.0.0.1:8787`.

## Working Flows

1. Start media in the exam panel to stream browser-derived telemetry.
2. Type or edit the subjective answer.
3. Watch the proctor WebSocket acknowledge frames.
4. Use the scenario buttons to inject gaze, tab, voice, face, or typing anomalies.
5. Submit the answer to run EquiGrade and issue a threshold credential.
6. Verify the generated `bafy-satya-*` CID in the credential panel.

## Real-World Data Boundary

The app pulls public India education indicators from the World Bank Indicators API:

- `SE.SEC.ENRR` secondary enrollment
- `SE.TER.ENRR` tertiary enrollment
- `IT.NET.USER.ZS` internet users

No private student data, official exam records, or live institutional surveillance feeds are used. Candidate records are local demo sessions.

## Crypto Boundary

The local MVP uses a real signed threshold credential:

- public verifier sees pass-threshold status
- exact score is not disclosed
- score commitment is hashed
- claim signature is verified server-side

The production zk-SNARK circuit source is scaffolded at `zk-service/circuits/score_threshold.circom`. Generating Groth16 proving artifacts requires a separate Circom/snarkjs setup step.

## Useful Commands

```powershell
npm test
npm run build
```
