# Contributing

- Before working on breaking changes or on new features requiring lots of
  development work, discuss the change in an issue.
- Update `README.md` with changes to the interface, e.g. new command-line
  options or MQTT topics.
- Add your changes to `CHANGELOG.md` under the `[Unreleased]` section.
- Install `pipenv` and the dependencies: `pipenv install --dev`
- Format the code: `pipenv run black .`
- Check the code style:
  `pipenv run pylint systemctl_mqtt` & `pipenv run pylint tests/*`
- Check the types: `pipenv run mypy systemctl_mqtt tests`
- Run the tests (requires a system D-Bus with `systemd-logind`, e.g. on a
  systemd-based host):
  `pipenv run pytest --cov=systemctl_mqtt --cov-report=term-missing --cov-fail-under=100`
