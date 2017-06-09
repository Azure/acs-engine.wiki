This is the official roadmap for the Microsoft acs-engine project. 

# 1.0.0 Roadmap

# 0.1.0
This is the first versioned release of acs-engine. Notable changes in this release include:
- A release process exists using [SemVer 2.0](http://semver.org/spec/v2.0.0.html) to version releases
- Using glide to manage go dependencies for the project

The definitive source of information is [the milestone](https://github.com/Azure/acs-engine/milestone/1)

# 0.2.0
- Improved CI for Core Scenarios pass for all walkthroughs
  - K8s and Windows: walkthrough works
  - DCOS: walkthrough
  - Swarm: walkthrough
  - Versioned APIs: deployments on each API version
  - All tests must be reliable and absent of intermittent platform failures
  - Automated tooling for tagging and creating a release
- Introduce golang coding conventions to project
- Making CI public
- [Kubernetes] GPU support on Kubernetes
- [Kubernetes] Support for cloud provider exponential backoff

The definitive source of information is [the milestone](https://github.com/Azure/acs-engine/milestone/2)

***

# Historical Releases

Below are the acs-engine releases that have already occurred. They are retained here for record-keeping, and they are arranged newest-to-oldest.
