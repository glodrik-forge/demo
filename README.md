# Glodrik demo

The playbook behind Glodrik's demo data: a project, an inventory, a credential and a template that runs it.

Both playbooks run on Ansible's implicit `localhost`, inside the execution environment, so they need no server.

- `hello.yml` says hello. Set `greeting_name` as an extra variable to change who it greets.
- `deploy.yml` pretends to deploy an application and reports what it would do. The demo template's survey asks for
  its variables, with a page and choices that show only for production.

Load the demo data into Glodrik, or remove it again, as described in Glodrik's
[installation guide](https://github.com/glodrik-forge/glodrik/blob/main/install/podman/README.md).

## License

[MIT](LICENSES/MIT.txt). Copy the playbook into your own projects as you like.
