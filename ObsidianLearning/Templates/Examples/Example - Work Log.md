---
cssclasses:
  - learning-note
---

> [!example] Example work log
> Shows how a filled-in daily log looks. Real logs are created with **Ctrl+P → Open today's daily note** and live in `Work/Log`. Keep them to about 5 minutes and skip empty sections.

## Worked on
- Set up the build environment for the test tools in Docker → [[Docker]]

## Learned
- A Dockerfile builds an image, and an image runs as a container → [[Docker]]
- `docker compose --env-file` passes variables to both the compose file and the Dockerfile → [[Docker]]

## Stuck / questions
- Why does the container lose its files on restart? Maybe volumes?

## Surprises / mistakes
- Variables set in the YAML didn't override the .env file the way I expected

## To process this week
- [ ] Add the image vs container distinction to [[Docker]]
- [ ] Look up Docker volumes and answer the restart question
- [ ] Make a card for what `--env-file` does
