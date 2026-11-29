# Changelog

All notable changes to `n8n-hubspot-competitor-battlecard-slack-just-in-time-bot` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-29

### Added
- **Competitor Battlecard Workflow (`workflow.json`):** Added `POST /webhook/competitor-battlecard` webhook ingress, header secret check (`crypto.timingSafeEqual`), deal property & call transcript competitor matching, win/loss stats lookup, and Slack battlecard assembly.
- **Sandbox Mode & Delivery Gates:** Added `sandbox_mode=true` and `enable_slack_delivery=false` safe defaults with simulated Slack output and fault-tolerant API/Slack error handling.
- **Repository Documentation & Examples:** Added `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.