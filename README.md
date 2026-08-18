# README

## Description 📖

tool-template is a repository containing a couple of dev tools already set
for my code development needs.
It has vocation to evolve especially if I learn a new programming language.

## How to use 🔄

- Start by installing pre-commit with `pip3 install pre-commit` Adjust depending
  on your system.
  You might have to force the installation system-wide on Linux.
- Checkout this repository.
- From here, you don't need the repository anymore for your project
- Remove the files that you don't need
- Adjust the rules as you want for each language you use
- Install the git hooks:
  `pre-commit install && pre-commit install --hook-type commit-msg` (the second
  command is required for the `commitizen` hook, which runs at the `commit-msg`
  stage to check your commit messages)
- To remove the repository: `git remote remove origin`
- Checkout your repository or start your project.

## License 🔑

MIT License Copyright (c) 2026 Sebastien Paoli See file LICENSE
for more information about the license.

## Available Tools 🛠️

The tools are called thanks to pre-commit and their integrations.
So, you should look at `.pre-commit-config.yaml` file to see
and adapt the tools called and remove tools that are not useful to you.

| Repo | Hook Name | Description |
| --- | --- | --- |
|   |   |   |
