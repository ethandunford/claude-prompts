# Audit and Identify Compatibility Shims Across the Project

## Objective
Perform a project-wide audit to identify compatibility shims, legacy workarounds, polyfills, fallbacks and redundant compatibility code.

The goal is to understand where compatibility code exists, why it was introduced, whether it is still required, and whether it can safely be removed.

## Scope

Scan the entire project, including:

- Application source code
- Shared utilities and helper functions
- Components and composables
- Configuration files
- Build and bundling configuration
- Dependencies and package integrations
- Platform-specific implementations
- Legacy code and deprecated APIs

Look specifically for:

- Browser compatibility shims and polyfills
- Legacy API fallbacks
- Feature detection and conditional implementations
- Backwards-compatibility wrappers
- Deprecated method replacements
- Runtime compatibility workarounds
- Duplicate implementations supporting older environments
- Environment-specific hacks and workarounds
- Dependencies included solely for compatibility purposes

## Investigation

For every identified compatibility shim:

1. Identify its location and purpose.
2. Explain what compatibility issue it addresses.
3. Determine which browsers, platforms or runtime versions require it.
4. Establish whether the supported environments still need it.
5. Identify whether native functionality or modern APIs can replace it.
6. Assess potential risks of removing or simplifying it.

## Deliverables

Produce a structured audit report containing:

- **File/location:** Where the compatibility code exists.
- **Description:** What it does and why it exists.
- **Compatibility target:** Which environment or legacy behaviour it supports.
- **Status:** Required, potentially redundant, obsolete or needs further investigation.
- **Recommendation:** Keep, simplify, replace or remove.
- **Risk:** Potential impact of making the change.

Group findings by priority:

- High: Obsolete shims or unnecessary compatibility layers that introduce maintenance overhead.
- Medium: Potentially redundant workarounds requiring verification.
- Low: Compatibility code that is still justified or requires further investigation.

## Important Constraints

- This is an investigation and reporting task only.
- Do not modify or remove any code.
- Do not upgrade dependencies as part of this task.
- Do not assume compatibility code is unnecessary without verifying the project's supported environments.
- Avoid flagging legitimate feature detection or intentional fallbacks as problems.

## Acceptance Criteria

- [ ] Entire project scanned.
- [ ] Compatibility shims and workarounds identified.
- [ ] Each finding includes its purpose and compatibility target.
- [ ] Findings categorised by priority and removal potential.
- [ ] Recommendations supported by evidence.
- [ ] Final report includes an overall assessment of compatibility-related technical debt.
- [ ] No application code modified.