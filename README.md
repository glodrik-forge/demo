# :test_tube: Glodrik demo

Two example playbooks for trying [Glodrik](https://github.com/glodrik-forge/glodrik). Both run on `localhost`
inside the execution environment, so you can try them without a separate managed host.

## :rocket: Try the demo

Follow the [first-job setup guide](https://github.com/glodrik-forge/glodrik/blob/main/install/ansible/README.md#the-first-job)
to add the demo project, inventory, and templates to your Glodrik installation. Then open **Templates** and try
**Demo Template** or **Demo Deployment**.

| Playbook | What it shows |
| --- | --- |
| [`hello.yml`](hello.yml) | Prints a greeting. Set `greeting_name` in the extra variables to change who it greets. |
| [`deploy.yml`](deploy.yml) | Prints the deployment choices from the survey. Choosing production reveals extra questions. |

## :speech_balloon: Get help

Use the [demo issue chooser](https://github.com/glodrik-forge/demo/issues/new/choose) for questions or bugs about
these examples.

## :robot: AI attribution

[AIA Primarily AI, New content, Human-initiated, Reviewed, Claude Opus 5.5, GPT-6.2 Sol v1.0](https://aiattribution.github.io/)

This demo is written with AI. Human authors decide what is built, and review and approve every change.

## :page_facing_up: License

The playbooks are under the [MIT License](LICENSES/MIT.txt).
