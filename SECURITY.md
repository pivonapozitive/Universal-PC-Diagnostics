# Security policy

## Scope

Universal PC Diagnostics reads local hardware and Windows management data and writes local files.
The main security/privacy risks are therefore:

* disclosure of identifiers in reports, screenshots or logs;
* an unsigned installer/executable being replaced or modified before execution;
* misuse of the optional elevation action;
* a malicious dependency or build step.

The application does not have a server component, accounts, telemetry or automatic updates.

## Reporting

Once the repository has a public issue tracker, report suspected vulnerabilities privately through
the repository's private security advisory feature rather than a public issue. Include the
version, Windows build, a concise reproduction and whether elevation was used. Do not attach real
MAC/IP addresses, serial numbers or personal data.

## Hardening notes for users

* Verify the source of release artifacts and, when signatures become available, the publisher
  signature.
* Treat exported reports and saved screenshots as potentially sensitive. Use the report redaction
  options and review files before sharing them.
* Run the application as a standard user unless low-level sensors/SMART access is needed. Only use
  the explicit **Run as administrator** action when you understand the UAC prompt.
* Keep Windows and the .NET runtime up to date if you build from source.
