# ingress-nginx images

Multi-arch (`linux/amd64`, `linux/arm64`) container images of the [chainguard-forks/ingress-nginx](https://github.com/chainguard-forks/ingress-nginx) controller, the maintained fork of the archived [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx).

The fork publishes source releases with NGINX security patches but no images. This repository builds each release from the fork's sources, including the patched NGINX base image, and publishes:

- `ghcr.io/cooptilleuls/ingress-nginx-controller:<version>`
- `ghcr.io/cooptilleuls/ingress-nginx-base:<version>` (the NGINX base the controller is built on)

New fork releases are picked up within an hour. Images carry SBOM and provenance attestations and are signed with cosign (keyless).

This is an unofficial, best-effort build, not affiliated with Chainguard or the Kubernetes project.

## Usage

With the upstream Helm chart:

```yaml
controller:
  image:
    registry: ghcr.io
    image: cooptilleuls/ingress-nginx-controller
    tag: v1.15.16
    digest: sha256:...
```

Verify a signature:

```console
cosign verify ghcr.io/cooptilleuls/ingress-nginx-controller:v1.15.16 \
  --certificate-identity-regexp '^https://github\.com/coopTilleuls/ingress-nginx-images/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```
