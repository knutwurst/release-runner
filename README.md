# release-runner

A GitHub Actions workflow that builds release packages of a private project on
GitHub-hosted runners: macOS arm64, macOS x86_64 and Windows x64.

- It runs only when started by hand (`workflow_dispatch`). Pushes, pull requests and forks
  start nothing.
- The source stays private. The workflow checks it out with a read-only token onto a
  throwaway runner. Nothing of it is stored in this repository, in a cache or in an
  artifact. The logs show one-line results only.
- The finished packages go to a draft release of the target repository. A person checks
  and publishes it.
- Third-party actions are pinned to commit SHAs, and Python comes from python.org with a
  pinned SHA-256 and a checked signature.

This repository holds no code of the project it builds.

## Support

If you like what I do, you can buy me a coffee*:

<p align="center">
  <a href="https://ko-fi.com/knutwurst"><img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-on%20Ko--fi-00BFA5?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support me on Ko-fi" height="56"></a>
</p>

<sub>*It doesn't have to be a big donation. A few cents show me who uses the tool and cares about where it goes next. That keeps me motivated, and I know I'm not coding for the bin ;)</sub>
