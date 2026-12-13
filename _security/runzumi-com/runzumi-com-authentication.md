---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runzumi-com-openapi-generated.yml
  format: yaml
  label: Runzumi API
  slug: runzumi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzumi-com/openapi/_ae-authored/runzumi-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for GitHub SSH access
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Runzumi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runzumi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Runzumi
provider_slug: runzumi-com
scheme_count: 1
schemes:
- evidence: When you connect via SSH, you authenticate using a private key file on your local machine.
  how_to_obtain: Add the public key to your GitHub account (see "Adding a new SSH key to your account").
  name: SSH key
  type: other
slug: runzumi-com-authentication
source_filename: runzumi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.github.com/en/authentication/connecting-to-github-with-ssh\nsources:\n- https://docs.github.com/en/authentication/connecting-to-github-with-ssh\n- https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account\n- https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys\n- https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent\ndescription: Authentication schemes for GitHub SSH access\nschemes:\n- type: other\n  name: SSH key\n  evidence: When you connect via SSH, you authenticate using a private key file on your local machine.\n  how_to_obtain: Add the public key to your GitHub account (see \"Adding a new SSH key to your account\").\ndocs: https://docs.github.com/en/authentication/connecting-to-github-with-ssh\n"
source_yaml_url: https://artifacts.apis.io/runzumi-com/authentication/runzumi-com-authentication.yml
summary_line: 1 scheme
tags:
- CI
- GitHub Actions
- Cloud Computing
- DevOps
- Cost Optimization
---
