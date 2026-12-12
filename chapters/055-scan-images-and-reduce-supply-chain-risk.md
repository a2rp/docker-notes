# Chapter 055 - Scan Images and Reduce Supply-Chain Risk

## An image includes more than your code

A container image can contain a base operating system, language runtime, application packages, and your code. A vulnerable dependency in any layer may affect the final image. Scanning helps identify known issues, but a scan is only a point-in-time signal; it cannot prove an image is safe.

A practical workflow:

1. Choose a maintained base image and a deliberate version.
2. Build from a small, reviewed context.
3. Generate an inventory or scan with an approved image scanner.
4. Review severity, exploitability, and available fixes.
5. Update dependencies and rebuild through a repeatable pipeline.
6. Retest the application and publish a new version.

Do not ignore a finding solely because it is inconvenient. Also do not blindly update every package without tests; updates can change behavior. Record exceptions with an owner and a review date.

## Image identity and provenance

Use clear tags for releases and preserve build information needed to trace an image to its source commit. Prefer signed or otherwise verifiable artifacts when your organization supports them. Do not deploy an unknown image just because its name resembles a trusted project.

## Solved exercise

**Question:** Does a clean scan mean an image has no security risk?

**Answer:** No. Scanners detect issues they know about and can miss misconfiguration, malicious code, or newly discovered vulnerabilities.

## Coding challenge: respond to a critical finding

A scan flags a critical issue in the base image and offers an updated version. What is a safe next sequence?

**Solution:** Review the finding, update to a maintained fixed base, rebuild, run tests and a new scan, then release through the normal review process. Keep the old version only if rollback is required and it remains safe to use.

## Key takeaways

Scan regularly, update through tested builds, trace image origin, and treat scan results as evidence to investigate rather than a guarantee.

## References

- [Docker Scout](https://docs.docker.com/scout/)
