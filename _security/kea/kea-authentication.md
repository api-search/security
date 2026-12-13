---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kea-openapi-generated.yml
  format: yaml
  label: Kea DHCP API
  slug: kea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kea/openapi/_ae-authored/kea-openapi-generated.yml
auth_types: []
description: Authentication schemes for Kea DHCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kea DHCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kea DHCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kea DHCP
provider_slug: kea
scheme_count: 1
schemes:
- evidence: Once you have configured Stork to use LDAP authentication, an option for LDAP will appear on the login page of the Stork web UI (in the "Pick a Method" drop-down list). Select LDAP, then enter an LDAP user name and password.
  name: LDAP
  type: other
slug: kea-authentication
source_filename: kea-authentication.yml
source_heading: Authentication Profile
source_url: https://kb.isc.org/docs/aa-01504.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kb.isc.org/docs/aa-01504.md\nsources:\n- https://kb.isc.org/docs/aa-01504.md\n- https://kb.isc.org/docs/aa-01503.md\n- https://kb.isc.org/docs/stork-ldap.md\n- https://kb.isc.org/docs/change-4892-exposed-multiple-problems-affecting-dnssec-inline-signing.md\ndescription: Authentication schemes for Kea DHCP\nschemes:\n- type: other\n  name: LDAP\n  evidence: Once you have configured Stork to use LDAP authentication, an option for LDAP will appear on the login page of the Stork web UI (in\n    the \"Pick a Method\" drop-down list). Select LDAP, then enter an LDAP user name and password.\ndocs: https://kb.isc.org/docs/aa-01504.md\n"
source_yaml_url: https://artifacts.apis.io/kea/authentication/kea-authentication.yml
summary_line: 1 scheme
tags:
- DHCP
- Open Source
- Server Software
- REST API
- Database Backend
- Technical Support
---
