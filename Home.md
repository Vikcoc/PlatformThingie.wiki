# Welcome to the PlatformThingie wiki!

## This is a place for me to write the process of making and hosting the platform from A to Z

The process goes something like this:
1. [Acquire some form of computer](/Vikcoc/PlatformThingie/wiki/Hardware).
2. Toggle the settings in the bios to allow for headless booting.
3. [Install a suitable OS for a server](/Vikcoc/PlatformThingie/wiki/OS).
4. [Put a reverse proxy on it](/Vikcoc/PlatformThingie/wiki/Reverse-proxy).
5. Expose the server to the internet. See if your ISP has [DDNS](https://www.cloudflare.com/learning/dns/glossary/dynamic-dns/).
6. Get HTTPS. Let's encrypt is a good option.
7. Start building the application.
8. Make containers with simple APIs for proofs of concepts. Play with docker and manually spooling up the application.
9. Upgrade to CI/CD pipeline. For example the Github actions on this repo.
10. Install Kubernetes on the server we have. It'll be a single node cluster but that's ok.
11. Deploy on the cluster.
12. Continue developing the application until satisfaction.