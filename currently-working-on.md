# Currently Working On

Updated 12 October 2026. The immediate focus is the wiki review and preparation
for broader board and recipe retesting. See the [Changelog](changelog) for
completed framework changes.

## Documentation

- Reviewing and finalising the general wiki one page at a time. many pages have been approved.
- Documenting board, common, peripheral and sensor packages from their actual
  configuration and recorded evidence.
- Reviewing the Tank Sense Basic guide, calibration instructions and validation
  notes. The prototype is complete for now; its public documentation review
  remains pending.
- Keeping each changelog update batch on its own page, linked from the main
  Changelog index.

## Compatibility and validation

- Planning broader revalidation of boards and recipes used in builds against
  ESPHome 2026.9 and 2026.10 beta. Record exact versions and results as each
  retest is completed; this is not a claim that all packages have passed.
- Checking board defaults and recipe overrides, including GPIO conflicts and
  the features actually exercised by each test.
- Recording config, compile, hardware and documentation evidence separately.
  Boards and recipes awaiting validation remain in development.

## Addons

- Developing the optional diagnostic RGB LED addon. It has historical compile
  evidence; automatic colours, fault priority, enable-switch persistence and
  dimming still need physical testing.
- Keeping addon requirements and behaviour documented in the wiki. The RGB
  addon remains in development and is not yet a public package.

## Cookbook follow-up

- Tank Sense Basic: follow up on full-range distance accuracy, calibrated tank
  estimates and wet/dry transitions of the independent low-level sensor.
- Weather Sense: continue the outstanding checks for the existing variants;
  confirm the hardware and scope before implementing Weather Sense v4.
- Hydro Sense: complete the remaining Basic hardware checks. Plus and Max
  require a project brief before device logic is added.
- SmartPad: complete feature-specific validation for the existing builds.
- Room Sense remains a documented framework example for the wider package
  documentation and revalidation work.

These follow-up items are not a fixed release schedule. The relevant YAML
header or project validation file remains the authority for what has been
tested and what is ready for use.
