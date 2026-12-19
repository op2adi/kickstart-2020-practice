# Kick Start 2020 Practice Arena

A browser-based practice workspace for all eight Google Kick Start 2020 rounds (32 problems), with C++17 and Python 3, sample/custom runs, archived test-data judging, and browser-local submission history.

## Source bundle

The complete source is in [kickstart-2020-practice.zip](./kickstart-2020-practice.zip). It contains the frontend, Cloudflare Pages Advanced Mode Worker, project README, and deployment helper.

## Deploy free with Cloudflare Pages

1. Open https://dash.cloudflare.com/?to=/:account/workers-and-pages/create/pages
2. Choose **Import an existing Git repository** and authorize Cloudflare to access this repository.
3. Select `op2adi/kickstart-2020-practice`.
4. Set production branch to `main`.
5. Set build command to:

   ```sh
   mkdir -p dist && unzip -q kickstart-2020-practice.zip -d /tmp/ks && cp -R /tmp/ks/kickstart2020/site/. dist/
   ```

6. Set build output directory to `dist`.
7. Deploy.

The build places `_worker.js` at the output root. Cloudflare Pages will run it as the project's Pages Function/Advanced Mode Worker and serve the static assets.

## Judge runtime

The app uses the public Judge0 CE endpoint for C++17 (language ID 54) and Python 3 (language ID 71). Its public endpoint is suitable for light practice but may be rate-limited or unavailable. It is not a guaranteed production execution service.

The Worker only proxies a fixed allow-list of Kick Start 2020 test-data archives from zibada.guru. Browser progress and submission history are stored locally. Some problems may require problem-specific validators for alternate acceptable outputs.

## Local preview

Extract the ZIP and serve `kickstart2020/site` using any static server. Sample and custom runs work independently of the archive proxy; official archived tests require the Cloudflare Worker.

This is an independent practice project, not affiliated with Google.