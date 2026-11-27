# Bark Server for TOS 7

This package runs Bark Server 2.4.0. Its HTTP API listens at `127.0.0.1:19560` on the NAS. To connect an iPhone, configure a private HTTPS reverse proxy on the NAS to that address and add the resulting URL in Bark. Keep device registration available only to intended users. The upstream API does not require a password for registration, so control access at the proxy or private network.

The container runs as UID and GID 1000. Back up `DockerAppData/bark-server` on the selected volume to preserve device registrations. The `/ping` endpoint can verify access through your proxy.

[Upstream deployment guide](https://github.com/Finb/Bark/blob/master/docs/deploy.md) · [Privacy policy](PRIVACY.md)
