# AGENTS.md

CDK (Python) app that deploys an Amazon Lex V2 bot: prompt in any language, Amazon Translate, then image generation with a Stable Diffusion 2.1 SageMaker endpoint. Images served through S3 + CloudFront; React (CRA) front end with Cognito. Region us-west-2, Lambda runtime Python 3.13, `aws-cdk-lib==2.277.0`. Everything lives under `cool-image-bot/`.

## Commands

Run from `cool-image-bot/`:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
(cd front_end && npm install && DISABLE_ESLINT_PLUGIN=true npm run build)   # must run before tests and synth
python -m pytest tests -q        # must pass
cdk synth                        # must pass (python3 app.py also synthesizes)
cdk deploy                       # real resources, incl. a GPU SageMaker endpoint: costs money
cdk destroy
```

## Gotchas

- The stack publishes `front_end/build`, so it must exist before `cdk synth` and before the stack test.
- `front_end/src/aws-exports.js` is gitignored. Create it from the README template (a provisional one is enough for the build); fill real values after deploy.
- `DISABLE_ESLINT_PLUGIN=true` is required for `npm run build` on current Node (`eslint-config-react-app` 7.0.1 fails with `Environment key "jest/globals" is unknown`).
- `layers/pil.zip` is a prebuilt Pillow layer for python3.13 x86_64. Rebuild it when the runtime changes: `pip install pillow --platform manylinux2014_x86_64 --only-binary=:all: -t python/ && zip -r pil.zip python requirements.txt`.
- `cool_image_hook` needs the Pillow layer plus `layers/common`. It builds the PNG with `Image.frombytes`; do not reintroduce numpy or a SciPy managed layer (3.8 only).
- `layers/bs4_requests.zip` is not used by the current functions.
- `aws_cloudfront_origins.S3Origin` is deprecated but works; leave it unless migrating to `S3BucketOrigin` on purpose.
- SageMaker model, image and instance settings are in `config.py` (JumpStart artifact + HF DLC, `ml.p3.2xlarge`); the Lex bot is imported from `bots/bot_files/*.zip`.

## Boundaries

- Always: run the tests and `cdk synth` before finishing.
- Ask first: `cdk deploy`/`destroy`, changing the Lambda runtime, SageMaker instance type or CDK version.
- Never: commit secrets, account IDs or a real `aws-exports.js`; hardcode model or service identifiers without checking the official docs.
