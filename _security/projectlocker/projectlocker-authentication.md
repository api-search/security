---
anonymous_access: false
api_key_in: []
auth_types: []
description: ProjectLocker uses SSH key authentication for Git access.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Projectlocker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Projectlocker declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Projectlocker
provider_slug: projectlocker
scheme_count: 1
schemes:
- evidence: Upload it to ProjectLocker using the Public Keys page.
  how_to_obtain: Generate an RSA key pair with ssh-keygen and upload the public key via the Git Public Keys page in your profile.
  name: SSH key
  type: other
slug: projectlocker-authentication
source_filename: projectlocker-authentication.yml
source_heading: Authentication Profile
source_url: https://help.projectlocker.com/help/how-can-i-setup-tortoisegit-on-windows
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.projectlocker.com/help/how-can-i-setup-tortoisegit-on-windows\nsources:\n- https://help.projectlocker.com/help/how-can-i-setup-tortoisegit-on-windows\ndescription: ProjectLocker uses SSH key authentication for Git access.\nschemes:\n- type: other\n  name: SSH key\n  evidence: Upload it to ProjectLocker using the Public Keys page.\n  how_to_obtain: Generate an RSA key pair with ssh-keygen and upload the public key via the Git Public Keys page in your profile.\ndocs: https://help.projectlocker.com/help/how-can-i-setup-tortoisegit-on-windows\n"
source_yaml_url: https://artifacts.apis.io/projectlocker/authentication/projectlocker-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Code Hosting
- Subversion
- Version Control
- Project Management
- CI/CD
---
