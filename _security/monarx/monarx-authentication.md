---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication bypass via a malicious Basic Authorization header that injects CRLF characters and manipulates the whostmgrsession cookie.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Monarx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Monarx declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Monarx
provider_slug: monarx
scheme_count: 1
schemes:
- evidence: By injecting raw \r\n characters via a malicious basic authorization header and manipulating the whostmgrsession cookie to skip the segment that would normally be encrypted, an attacker can write attacker-controlled properties — like user=root — directly into their own session file in plaintext.
  header: Authorization
  location: header
  name: Basic
  type: http-basic
slug: monarx-authentication
source_filename: monarx-authentication.yml
source_heading: Authentication Profile
source_url: https://www.monarx.com/press-news/copy-fail-cpanel-whm-auth-bypass
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.monarx.com/press-news/copy-fail-cpanel-whm-auth-bypass\nsources:\n- https://www.monarx.com/press-news/copy-fail-cpanel-whm-auth-bypass\n- https://www.monarx.com/press-news/wordpress-7-0-3-pre-auth-xss-threatshield-already-deployed\ndescription: Authentication bypass via a malicious Basic Authorization header that injects CRLF characters and manipulates the whostmgrsession\n  cookie.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: By injecting raw \\r\\n characters via a malicious basic authorization header and manipulating the whostmgrsession cookie to skip the\n    segment that would normally be encrypted, an attacker can write attacker-controlled properties — like user=root — directly into their own\n    session file in plaintext.\n  location: header\n  header: Authorization\ndocs: https://www.monarx.com/press-news/copy-fail-cpanel-whm-auth-bypass\n"
source_yaml_url: https://artifacts.apis.io/monarx/authentication/monarx-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Web Hosting
- Artificial Intelligence
- Threat Detection
---
