# AGENTS.md: the demo

Rules for anyone, human or agent, changing this repository: example playbooks for trying Glodrik.

- The playbooks run on `localhost` in the execution environment, with no managed host, no secrets and nothing
  downloaded. Keep them that way, short and readable for someone seeing Glodrik for the first time.
- Glodrik's demo data (`api/src/glodrik_api/demo.py` in the glodrik repository, loaded as the install guide's
  "The first job" says) has templates and a survey for `hello.yml` and `deploy.yml`. Renaming a playbook or a
  variable breaks it: change both.
- New files start with the same copyright and license lines as the others (MIT); `reuse lint` checks it.
- Check: `ansible-lint` and `reuse lint`, and run a changed playbook (`ansible-playbook -i localhost, -c local …`).
