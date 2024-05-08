# Welcome to the PlatformThingie wiki!

## This is a place for me to write the process of making and hosting the platform from A to Z

The process goes something like this:
1. [Acquire some form of computer](/Vikcoc/PlatformThingie/wiki/Hardware).
2. Toggle the settings in the bios to allow for headless booting.
3. [Install a suitable OS for a server](/Vikcoc/PlatformThingie/wiki/OS).
4. [Put a reverse proxy on it](/Vikcoc/PlatformThingie/wiki/Reverse-proxy).
5. Expose the server to the internet. See if your ISP has [DDNS](https://www.cloudflare.com/learning/dns/glossary/dynamic-dns/).
6. Get [HTTPS](/Vikcoc/PlatformThingie/wiki/HTTPS).
7. Start building the application.
8. Use [Docker](https://www.docker.com/) to practice running a distributed app on the server.
9. Make a CI/CD pipeline. GitHub actions seems simple [enough](/Vikcoc/PlatformThingie/blob/main/.github/workflows/BuildAndTest.yml).
10. [Install](/Vikcoc/PlatformThingie/wiki/Kubernetes-on-bare-metal) Kubernetes on the server.
11. [Deploy](/Vikcoc/PlatformThingie/wiki/Deployment) on the cluster.
12. Continue developing the application until satisfaction.