# Security posture

This is a static educational site. It has no server-side execution, authentication, database, telemetry, API integration, credential collection or runtime package dependencies. Progress remains in local browser storage. External links open with `noopener noreferrer`. Search input is not evaluated or injected as HTML. Python samples deliberately omit credentials.

Use HTTPS hosting. Do not add secrets to this repository. If extending the project with APIs, authentication, analytics or uploads, perform a threat model and security review first. This low-attack-surface design cannot guarantee that the site or hosting environment has zero vulnerabilities.
