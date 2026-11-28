## Hi, I'm Alex

I'm a PMP®-certified project manager working on industrial and OT/IT programme
delivery. I've managed up to six time-and-materials programmes at once, running
delivery governance, client and stakeholder engagement, and project controls
across risk, schedule, and change.

On a critically late project, I halved the forecast delay, from at least 6 weeks
to 3, by running documentation, hardware lab setup, and software work in parallel.

The toolkit below takes the checks I'd otherwise run by hand in a spreadsheet
(schedule health, earned value, risk trends, change control) and turns them into
small Python tools that produce the same report every time.

**Background:** project management and project engineering on PLC, HMI, and
control-system delivery, including plant and process scripting (VBScript,
Structured Text, FBD), coordinating multi-discipline engineering teams.
BEng (Hons) Aerospace Engineering, University of Manchester.

[LinkedIn](https://www.linkedin.com/in/alexandru-nicolau-b64274165)

### Project Controls Toolkit

Six practical tools that operationalize core project-controls disciplines
as software, each reading from CSVs and producing charts plus a saved
report. All six also share one fixed status color convention (good,
warning, serious, critical) and chart style, the same single RAG standard a
project controls function would enforce across a programme, not six
different ad-hoc looks:

**Integration**
- [project-controls-reporting-engine](https://github.com/alexc-hue/project-controls-reporting-engine):
  composes four of the tools below (schedule, EVM, risk, change) against
  one consistent programme into a single integrated status report, no new
  logic, just the four disciplines' findings shown side by side.

**Schedule Integrity**
- [schedule-health-analyzer](https://github.com/alexc-hue/schedule-health-analyzer):
  Critical Path Method, baseline vs current schedule, float erosion, and a
  Schedule Health Score.

**Decision Support**
- [recovery-scenario-planner](https://github.com/alexc-hue/recovery-scenario-planner):
  models and ranks recovery interventions (add resources, re-sequence,
  accept delay) against a programme's schedule/cost/risk status, the
  toolkit's decision layer: the other five tools report a status, this one
  recommends what to do about it.

**Portfolio Reporting**
- [project-controls-dashboard](https://github.com/alexc-hue/project-controls-dashboard):
  EVM (SPI/CPI/EAC/ETC/VAC), milestone tracking, risk register, and change
  register, in one status report.

**Risk & Change**
- [risk-trend-tracker](https://github.com/alexc-hue/risk-trend-tracker):
  risk register tracked over time: exposure trend, per-risk trajectory,
  and mitigation effectiveness.
- [change-control-register](https://github.com/alexc-hue/change-control-register):
  cumulative budget/schedule creep from approved changes, decision cycle
  time, stale pending changes flagged.

### How the repos are kept honest

The sample output in each README is tested against what the code actually
prints, so the numbers can't drift out of date. Where code review found a
bug in the calculations or the report, there's a regression test for it,
checked to fail without the fix. Every repo is versioned, with a changelog
saying what changed in each release. Same thing I'd expect from a controls
function: a baseline, a change record, and numbers you can trace back to
where they came from.

A note on the code itself: project-controls-reporting-engine and
recovery-scenario-planner don't import the other four tools' logic, they
vendor it, copies of the EVM, CPM, and risk-scoring modules. That's a
deliberate convention, not copy-paste sloppiness: every repo in this toolkit
needs to stand alone and be cloneable on its own. Each copy records the
source commit it came from, and CI checks both that nobody has edited the
copy and that the source hasn't moved on without it.

### Beyond the toolkit

A few fixes merged into other people's codebases. Same habit as the toolkit:
check the record against the source of truth, fix what's wrong.

- **NVIDIA's OpenUSD learning repository:** documentation and example
  corrections, one of which grew to cover every affected lesson after the
  maintainer asked for the rest, and a later one so that a lesson's example
  runs when copied out of the page.
- **NetBox device-type library:** a Huawei server spec correction, checked
  against the manufacturer's datasheet.
- **LibreNMS** (network monitoring): a crash when an APC UPS reported a
  malformed date, fixed with a regression test; an IPMI settings page that
  failed to load; and SNMPv3 auto-discovery that tried an empty credential
  set first and failed before reaching the configured ones.
- **phpIPAM:** an API endpoint that returned an empty 500 error, traced to
  its root cause, and an undefined variable that flooded the rack position
  list in the device edit dialog with warnings.
- **Salt** (configuration management): a logging documentation example that
  pointed readers at the wrong log format field.

### Applied: data center practice models (synthetic data)

Two separate repos that apply the same methods to data center delivery.
Everything in them is made up; they are practice models, not a record of
real data center work.

- [commissioning-readiness-gate](https://github.com/alexc-hue/commissioning-readiness-gate):
  per data hall, a ready / conditional / not-ready verdict with reasons for
  starting the next commissioning level (L1 to L5, strict sequencing),
  from the punch list, a design-load vs provisioned power and cooling
  check, and assets read from NetBox.
- [facility-status-digital-twin](https://github.com/alexc-hue/facility-status-digital-twin):
  CPM schedule status placed on a facility layout, built on the toolkit's
  CPM and EVM engines: one OpenUSD block per activity, colored by status.
  The facility is a grid of placeholder blocks, not a real data hall.

### Tools I work with

Project controls methods (EVM, CPM, schedule and risk analysis),
operationalized in Python (pandas, matplotlib), Excel, and Power BI. Also
comfortable in MATLAB.
