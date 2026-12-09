# gitlab-runner

## Configuration
```bash
mkdir -p ~/.config/containers/certs.d/${GITLAB_URL}
cp /tmp/ca.crt ~/.config/containers/certs.d/${GITLAB_URL}/ca.crt

mkdir -p ~/.config/containers/certs.d/${REGISTRY_URL}
cp /tmp/ca.crt ~/.config/containers/certs.d/${REGISTRY_URL}/ca.crt

mkdir -p ~/.config/containers/systemd/gitlab-runner   
vi ~/.config/containers/systemd/gitlab-runner.container
cp -R ${CERTS_FOLDER}/ ~/.config/containers/systemd/gitlab-runner/certs
systemctl --user daemon-reload
systemctl --user start gitlab-runner
podman exec -it gitlab-runner bash # register runner
vi ~/.config/containers/systemd/gitlab-runner/config.toml # configure runner
systemctl --user restart gitlab-runner
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.