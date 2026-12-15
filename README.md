# Exposure · Team void

**Dark Factory Hackathon · Exposure track**

Exposure tracks deployed software, measures risk from advisories and plans package upgrades within a maintenance budget. Planner, Builder and Checker built the four stages in one BAND Desktop room. You can run the service and the published checks without a BAND account.

## Check out the submission

```sh
git clone --single-branch --branch hackathon/dark-factory-2026 https://github.com/RafalW3bCraft/dark-factory-exposure.git exposure
cd exposure
git rev-parse HEAD
```

The four folders come from [8759656](https://github.com/RafalW3bCraft/dark-factory-exposure/commit/8759656191049df8e66d55939e7e7f5bb3a737e4). Each folder matches the original verified revision for that stage.

| Folder | Revision | Start here |
|---|---|---|
| Stage 1 | `a98412f` | [Run stage 1](stage-1/RUN.md) |
| Stage 2 | `874f983` | [Run stage 2](stage-2/RUN.md) |
| Stage 3 | `976e6fa` | [Run stage 3](stage-3/RUN.md) |
| Stage 4 | `960238a` | [Run stage 4](stage-4/RUN.md) |

## Start the final stage

From the checkout root, use Docker Engine with its daemon running. Leave the container running while checking the service in a second terminal.

```sh
docker build -t exposure-stage-4 stage-4
docker run --rm -e PORT=8080 -p 127.0.0.1:8080:8080 exposure-stage-4
```

```sh
curl -fsS http://127.0.0.1:8080/health
```

Open [the dashboard](http://127.0.0.1:8080/dashboard) for stages 2–4. Enter the operations token from your test fleet. Starting a fresh service does not load the demonstration data. SQLite stores state under `/data` for the lifetime of the container. Removing the container removes that data.

## Run the published checks

From the submission root, check out the organizer's kit as a sibling directory. Use Python 3.12 or later and a running Docker daemon.

```sh
git clone https://github.com/band-ai/starfield-buildathon-2026.git ../exposure-kit
cd ../exposure-kit
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r harness/requirements.txt
python -m harness check ../exposure --track exposure
python -m harness run --track exposure --repo ../exposure --all --mode isolated
=======
```sh
# from a checkout of this repository at the judged commit
git clone https://github.com/RafalW3bCraft/dark-factory-exposure.git exposure
git -C exposure rev-parse HEAD        # compare with the recorded judged commit

# offline layout/gate check
python -m harness check exposure --track exposure

# build and test every folder, exactly as judged (isolated network, no outbound)
python -m harness run --track exposure --repo exposure --all --mode isolated
```

The published checks are samples. Each folder should claim its stage, including the preceding suites. The probe for the next stage is expected to fail. The organizers determine the graded result.

## Evidence and credits

- [Factory design and costs](FACTORY.md) and [seat mandates](mandates/) describe the workflow.
- `room.json` is the full BAND room export. `usage.json` reports model usage for three seat sessions. Both files are unchanged.
- The original dashboard may require horizontal scrolling on phones. The later layout changes on the default branch are excluded here.
- The [MIT license](LICENSE), packaging notes and optional media checker were added outside the run. The two files in `tools/` were reused from Account Desk preparation at `b10e5d1`. They do not build or score the service. The walkthrough combines edited BAND footage, a labeled post-run demonstration and ElevenLabs narration.
- Optional file checks require Node.js 22+, Poppler and FFmpeg. From this checkout run `node --test tools/media-check.test.mjs` and `node tools/media-check.mjs deck.pdf walkthrough.mp4` with the paths to your files.
=======
- `room.json` is the unchanged Band full-session download (`scope: full`) for the run that
  produced these folders; it is the record that the code came out of the room.
- `usage.json` was produced with `python -m harness usage <workspace>` and covers the three
  seats only.
- `FACTORY.md` records the measured cost, the defects the review caught, and what failed.
- After the room closed, the operator made the dashboard's row layout responsive at phone
  widths and added the repository's `LICENSE`; no service behaviour changed.

## License

[MIT](LICENSE).
