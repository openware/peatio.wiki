### A few things you should note before installation and  setup
**RUNNING AN EXCHANGE IS HARD.**

This repository is not a turnkey solution and will require engineering and design of security process by your company, with or without our assistance. This repository is one component among many we recommend using for composing an enterprise-grade exchange. It is highly recommended to deploy a UAT environment and build automated tests for your needs, including Functional tests, Smoke tests, and Security vulnerability scans. You may not need to have an active developer on Peatio source code, however, we recommend the following team setup: 1 dev/ops, 3 frontend developers (react / angular), 2 QA engineers, 1 Security Officer.

**SECURITY KNOWLEDGE IS A REQUIREMENT.**

Peatio cannot protect your customers if you leave your admin password `1234567`, or open sensitive ports to the public internet. No one can. Running an exchange is a very risky task because you're dealing with money directly. If you don't know how to make your exchange secure, hire an expert.

You must know what you're doing, there's no shortcut. Please get prepared before you continue:

* Rails knowledge
* Security knowledge
* Cloud and Linux administration
* Docker and Kubernetes administration
* Micro-services and OAuth 2.0

### The are two setups of Peatio:

| **[[Local development setup \| Local development setup]]** | **[[ Production setup \| Production setup]]** | 
| :---: | :---: |
| This setup you should use for <br> development and for figuring out <br> how the platform works. | This is for enterprise <br> purpose and business.|
