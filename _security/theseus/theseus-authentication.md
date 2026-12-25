---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: Theseus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Theseus declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: Theseus
provider_slug: theseus
scheme_count: 0
schemes: []
slug: theseus-authentication
source_filename: theseus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: https://docs.theseus.us/cyclops/developers/edge-api\ndocs: https://docs.theseus.us/cyclops/developers/edge-api\nname: Theseus authentication\nschemes: []\nunauthenticated: true\nnote: >-\n  The Cyclops Edge API (v2 on port 5050, legacy on port 5000) is device-local and has no authentication.\n  Docs: \"Neither port has authentication. Anyone who can reach ports 5050 or 5000 can control Cyclops.\n  Make both ports reachable only on the aircraft's own network or data link.\" Network isolation is the only\n  documented control. Separately, the Cyclops installer (packages.theseus.us/install.sh) and license activation\n  prompt for a Theseus account email and password (https://docs.theseus.us/cyclops/cyclops-computer/example-pi-5-setup/vns-sdk-setup);\n  that is account login for installation, not an API credential scheme.\n"
source_yaml_url: https://artifacts.apis.io/theseus/authentication/theseus-authentication.yml
summary_line: 0 schemes
tags:
- Company
- Drones
- Defense
- GPS-Denied Navigation
- Visual Positioning
- Autonomy
- MAVLink
- Edge Computing
---
