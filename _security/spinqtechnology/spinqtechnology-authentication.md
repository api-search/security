---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SpinQ Technology Authentication
name_suffix: Authentication
oauth_flows: []
overview: SpinQ Technology declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SpinQ Technology
provider_slug: spinqtechnology
scheme_count: 2
schemes:
- description: '"In order to use SpinQ''s online experimental platform, you have to first register and add a public SSH key on https://cloud.spinq.com." "Username and key information are required to use the cloud backend." Called as get_spinq_cloud(username, keyfile), keyfile being the path to the private key.'
  name: SpinQ Cloud SSH key
  non_interactive: true
  surface: SpinQ Cloud (via SpinQit get_spinq_cloud)
  type: ssh-key
- description: '"configure_account(username, password) Configure the username and password that registered on the quantum computer." Device addressed by configure_ip / configure_port.'
  name: Local NMR quantum computer account
  non_interactive: true
  surface: Local SpinQ NMR quantum computer (NMRConfig)
  type: username-password
slug: spinqtechnology-authentication
source_filename: spinqtechnology-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://doc.spinq.com/doc/spinqit/programming/backend/backend.html\ndocs: https://doc.spinq.com/doc/spinqit/programming/backend/backend.html\nschemes:\n- name: SpinQ Cloud SSH key\n  type: ssh-key\n  surface: SpinQ Cloud (via SpinQit get_spinq_cloud)\n  description: '\"In order to use SpinQ''s online experimental platform, you have to first register and add a public SSH key on https://cloud.spinq.com.\" \"Username and key information are required to use the cloud backend.\" Called as get_spinq_cloud(username, keyfile), keyfile being the path to the private key.'\n  non_interactive: true\n- name: Local NMR quantum computer account\n  type: username-password\n  surface: Local SpinQ NMR quantum computer (NMRConfig)\n  description: '\"configure_account(username, password) Configure the username and password that registered on the quantum computer.\" Device addressed by configure_ip / configure_port.'\n  non_interactive: true\n\
  note: No OpenAPI securitySchemes exist; SpinQ publishes no REST reference. The cloud docs at https://cloud.spinq.com/#/docs are a JavaScript shell that rendered no text (fetch-url.py, all strategies), so no OAuth scopes or token flow are documented here.\n"
source_yaml_url: https://artifacts.apis.io/spinqtechnology/authentication/spinqtechnology-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Quantum Computing
- Superconducting Qubits
- NMR Quantum Computers
- Quantum Cloud
- Quantum Software
- Hardware
- China
---
