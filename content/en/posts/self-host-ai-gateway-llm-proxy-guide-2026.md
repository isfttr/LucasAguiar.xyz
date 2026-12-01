---
date: 2026-12-01T15:05:10-03:00
draft: true
title: "Self-Host an AI Gateway in 2026: Route Every LLM Through One API"
description: "Self-host an AI gateway in 2026: route every LLM (LiteLLM, GoModel, local models) through one OpenAI-compatible API with budgets, logging, and guardrails."
featured_image: ""
categories:
  - article
  - tutorial
tags:
  - ai-gateway
  - llm
  - selfhosted
  - homelab
  - litellm
---

If you run more than one large language model — a local Llama or Qwen in your homelab, Claude for coding, GPT for other tasks, and a provider or two for embeddings — you have probably felt the friction: every provider speaks a slightly different dialect, every one bills separately, and there is no central place to see what you actually spend or to cap that one runaway cron job that keeps calling the expensive model. An **AI gateway** solves exactly this by sitting between your applications and every model provider, giving you a single OpenAI-compatible endpoint, per-key budgets, request logging, and guardrails.

This guide shows you how to self-host an AI gateway in 2026, compare the main open-source options (LiteLLM and the younger GoModel), and wire it into your homelab without locking yourself into a vendor's managed tier.

## Why an AI gateway and not just hardcoded API keys

Once you have more than one model provider, hardcoding keys in every script and app stops scaling. You end up with:

- **No single dashboard** for usage, latency, and cost across providers.
- **Uncapped spend** — a misconfigured agent loop can burn through a monthly quota on a frontier model.
- **vendor lock-in at the code level** — your app talks to Anthropic's SDK today, so switching to a local model means rewriting it tomorrow.

The gateway standardizes this by exposing a **single API** (typically OpenAI-compatible) that speaks your provider's native format on the backend. Your application only ever talks to the gateway; the gateway deals with An Anthropic, OpenAI, a local vLLM server, or whatever else you add.

This pattern is exactly the kind of thing that keeps working years down the line: no matter what new model or provider ships, your app still points at one local endpoint. It dovetails with the self-hosted approach covered in my guide to [running large LLMs on low-VRAM GPUs]({{< relref "posts/run-70b-llm-low-vram-gpu-guide-2026/" >}}), where combining a local gateway with local models gives you privacy and cost control at the same time.

## What an AI gateway actually does

At its core the API gateway is a reverse proxy for LLM traffic, but the useful features go beyond forwarding:

- **Unified API**: expose `POST /chat/completions` in OpenAI or Anthropic format, translate to any backend provider.
- **Model routing and fallbacks**: map a friendly model name (`gpt4` → your local Qwen, `claude` → the real Anthropic model) and fail over when one provider is down.
- **Usage tracking and budgets**: log every request, token count, and dollar spend; set per-key or per-team limits.
- **Rate limiting**: prevent a single script from hammering an expensive endpoint.
- **Guardrails**: block certain prompts or outputs, tokenize or redact data before it leaves your network.
- **Key management**: issue scoped keys instead of handing out provider credentials.

## The main open-source options in 2026

### LiteLLM

LiteLLM (github.com/BerriAI/litellm) has been the default choice for several years. It is a Python-based proxy with a huge provider catalog (100+ providers), an admin UI, and a solid config format. The two pieces — the proxy server and the underlying client SDK for many languages — make it easy to adopt. Because it is mature, you will find the most documentation and community answers for it.

It trades some efficiency for that breadth: the proxy is a fairly heavy Python service, and a common complaint is the large Docker image and nonzero gateway latency on high-throughput workloads.

The quick-start path is short. With Docker, a minimal `config.yaml` and the HTTP endpoint running, you can point any OpenAI-compatible client at it and start routing. Detailed setup is in the [official docs](https://docs.litellm.ai/docs/proxy/quick_start).

### GoModel

GoModel (github.com/ENTERPILOT/GoModel) is the interesting newcomer, launched on [Hacker News in April 2026](https://news.ycombinator.com/item?id=47849097) and positioned explicitly as a LiteLLM alternative. It targets speed and a small footprint: a ~23 MB Docker image, roughly 17x smaller than LiteLLM's, and the project publishes a [reproducible benchmark](https://github.com/ENTERPILOT/ai-gateway-reproducible-benchmark) claiming far lower gateway overhead and memory use.

Since launch it has added MCP proxying, guardrails, a plugin system, an Anthropic-compatible API, native rate limits, and a LiteLLM migration command (so you can port an existing config rather than rewriting it). It speaks the same OpenAI-compatible dialect, so the migration story is pragmatic.

The pitch of "fastest AI gateway" is worth validating against your own workloads rather than trusting marketing numbers, but for a homelab the small image and low idle memory are genuinely attractive — you can run it as one more lightweight container instead of a whole Python stack.

## Picking the right one for your homelab

There is no single winner; it depends on what you are optimizing:

- **Max compatibility and provider coverage** → LiteLLM. If you need an exotic provider or an edge feature first, its catalog is the safest bet.
- **Minimal footprint and low latency** → GoModel. Great when the gateway itself must be lean alongside other containers.
- **Deep seat in a big company with audit needs** → managed or enterprise options (like OpenRouter for a hosted metering layer) may make sense, but for a personal homelab self-hosting keeps your data local.

A pragmatic approach is to start with a **proxy to your existing apps first** — run either gateway in front of the models you already use, wire real fallbacks, and only then add budgets. You can prototype in Docker and swap engines without changing your app because both expose an OpenAI-compatible API.

## A minimal setup you can run tonight

The fastest way to feel the difference is a Docker Compose file with a gateway in front of two providers: one local model in a vLLM/Ollama container and one cloud API.

A compact `docker-compose.yml` mounts your gateway config, exposes port `4000` (LiteLLM) or the GoModel port, and defines the model mappings. In the gateway config you list your providers — a local `ollama` backend and a cloud provider like OpenAI or Anthropic — and assign friendly model names.

Anthropic-style and OpenAI-style apps now both point at `http://localhost:4000`, and the gateway translates. You can then enable request logging in the gateway and watch a single dashboard for every dollar spent across both providers.

From there, the same interface your scripts already use can get **per-key rate limits** (the gateway config supports `max_budget` and request caps), so a forgotten nightly job can no longer drain a frontier-model credit.

## What to watch out for

- **Provider dialect drift**: providers occasionally change fields even within their OpenAI-compatible APIs. Gateways track a catalog of these changes, but pin your gateway version and test after provider updates.
- **Latency overhead**: every hop adds some time. For chat this is usually negligible; for high-throughput batch jobs measure it with your own workloads before committing.
- **Security of the proxy itself**: the gateway holds the keys to every provider, so treat it like any other privileged service — keep it only reachable on your local network, and read the security notes in each project. Supply-chain incidents have hit AI tooling recently, so verify images and pin versions (the same vigilance that matters for [prompt injection via HTTP headers]({{< relref "posts/prompt-injection-http-headers-guide-2026/" >}}) applies to the gateway itself).
- **Cost accounting includes non-chat tokens**: embeddings and image calls are billed too; make sure your gateway counts them if you rely on budgets.

## Conclusion

An AI gateway converts a messy multi-provider setup into a single, observable, budgeted endpoint — and it is a genuinely evergreen piece of infrastructure because it does not care which model or provider you adopt next. For a homelab, starting with a lean option like GoModel or the battle-tested LiteLLM in Docker, wired to one local model and one cloud model, takes an evening and immediately gives you unified logging, routing, and spend control.

If you are only starting to self-host models, you can pair a gateway with a local inference server to keep requests on your own hardware — see how far you can push [large LLMs on low-VRAM hardware]({{< relref "posts/run-70b-llm-low-vram-gpu-guide-2026/" >}}) once the plumbing is in place.

Also read:

- [How to Update Open WebUI Self-Hosted [2026]]({{< relref "posts/how-to-update-open-webui-2026/" >}})

---

You can reach me to talk about this and other topics at <contact@lucasaguiar.xyz>