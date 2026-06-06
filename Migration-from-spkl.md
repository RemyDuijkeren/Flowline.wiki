# Migration from spkl

> This guide is work in progress. Full content coming June 2026.

Flowline is the natural successor to [spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl).
The core workflow — attribute-driven plugin registration, web resource push — is the same;
Flowline extends it with Custom API support, a single-assembly model, full Git-based ALM, and modern PAC auth.

A step-by-step migration guide covering:

- Replacing `[CrmPluginRegistration]` with `[Step]` and `[CustomApi]`
- Moving from `spkl.json` web resource mapping to `WebResources/dist/`
- Switching auth from spkl's credential store to `pac auth create`
- Setting up the Flowline project structure on an existing repo

...is coming as part of the v1 release documentation.

In the meantime, see [[Plugin-Registration]] for the full attribute reference,
and [[Getting-Started]] for the project structure.
