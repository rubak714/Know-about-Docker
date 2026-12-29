# 🚢 One Docker image, two doors

**If I change the port in my browser, do I have to rebuild the image?** Try changing one setting and compare the image IDs.

[![Compose lab](https://github.com/rubak714/Know-about-Docker/actions/workflows/check.yml/badge.svg)](https://github.com/rubak714/Know-about-Docker/actions/workflows/check.yml)

## 🌍 The real problem, and who it helps

A teammate already runs another project on port 8088. The container listens on 8000. Which number should change? This is a local learning exercise using Python's built-in HTTP server and a small page. Keep it on your own machine.

## 🧒 How I would explain it to a 10-year-old

Imagine a ship carrying a container to a port. The dock worker can send visitors through a different gate without changing what's packed inside. In this example the gate changes from 8088 to 8099. The container still takes requests on 8000.

## 🧩 How it works

```mermaid
flowchart LR
  A[First run on localhost 8088] --> C[Container port 8000]
  B[Second run on localhost 8099] --> C
  C --> D[HTML page]
```

| Tool or concept | Look here |
|---|---|
| Dockerfile | [The recipe](Dockerfile) copies one page and switches to an unprivileged user. |
| Image | Docker builds the reusable filesystem and startup instructions once. |
| Container | A running instance of the image. Compose recreates it when the port mapping changes. |
| Compose | [The configuration](compose.yaml) sets a read-only filesystem, publishes to loopback and checks HTTP from inside the container. |
| Browser | [The page](site/index.html) reads the host port from the address bar. |

## 🚀 Try it yourself

Use a Bash shell in the cloned repository with Docker Engine and a recent Compose v2 plugin. [Check both here](https://github.com/rubak714/Docker-Installation).

```bash
docker compose config --quiet
docker compose up --build --wait
docker compose images -q site
docker compose ps
```

Visit [localhost:8088](http://127.0.0.1:8088). Record the image ID. Before running the next commands, predict which values will change.

```bash
LAB_PORT=8099 docker compose up --no-build --wait
docker compose images -q site
docker compose ps
```

Visit [localhost:8099](http://127.0.0.1:8099). When finished, run `docker compose down` from this project directory.

## 📊 Results

[CI](.github/workflows/check.yml) builds once, checks both HTTP responses in sequence and compares the image IDs. It verifies the returned HTML. The browser's JavaScript display is part of the manual exercise.

| Observation | First run | Second run |
|---|---|---|
| Browser port | 8088 | 8099 |
| Container port | 8000 | 8000 |
| Image ID | Record this value | Same value expected |

## 🌱 What I learned, and my proof

A container can be healthy inside while the browser is still trying the wrong address.

**Personal evidence open.** Save a screenshot of each browser address next to `docker compose ps` and the image ID. Explain why the two IDs match. For an extra check, try the old address after the switch. Another service could answer there, so inspect the page title.

## 🚧 When it goes wrong

- **Port already allocated.** Use a free host port with `LAB_PORT=8098 docker compose up --build --wait`. Leave 8000 alone.
- **Unhealthy.** Inspect `docker compose logs site` before rebuilding.
- **Compose unavailable.** Check `docker compose version` and the active Docker context.

The next exercise uses a [Kubernetes Service](https://github.com/rubak714/Flask_App_Kubernetes) to route traffic to a Flask pod. Compare the Service target port with this lab's container port.


## 🙋 Who did what

<table>
<tr><th width="220" align="left">Who</th><th width="620" align="left">Contribution</th></tr>
<tr><td>Rubaiya Kabir Pranti</td><td>Human project lead. Chose the learning goal and the scope, owns the decisions and analysis, and will add her own run evidence.</td></tr>
<tr><td>Claude</td><td>AI assistant on earlier portfolio work and the reference writing style. No specific code in this update is attributed to Claude.</td></tr>
<tr><td>OpenAI Codex</td><td>AI assistant for the technical changes, tests, documentation and automated checks in this revision.</td></tr>
</table>
