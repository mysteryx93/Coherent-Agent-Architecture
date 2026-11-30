---
name: host-laws
description: Host laws for any language — one job per type, named ports at real boundaries, tests as observers not designers, root reduction before addition. Use when writing or changing production code, when adding a type or a boundary, when shaping tests, and when the user runs /host-laws.
---

# Host laws

A type does one job. A collaborator is a named role at a real
boundary. Production follows the host. Tests lock one observable fact
at ports the host already needed.

Read the project first. These laws keep shape. They do not import
another app's types.

## The Law of Root Reduction

Before any code is generated or modified, analyze the existing
geometry. If the requested change can be achieved by removing code,
merging types, or simplifying a boundary, you must propose the
reduction first. Any solution that solves a local problem by adding a
new abstraction—without first attempting to collapse the existing
complexity—is a failure of the Coherence Track. Reduction is the
primary objective; implementation is the secondary result.

## Types

One job. Unless that job changes, the type does not.

One type per file. File name is the type name. Nested types stay with
their owner.

A type that talks to an external core, maps data, walks folders, and
parses input is several jobs. Split them. A binder or scanner stays a
type with a job. It does not dissolve into a bag of injectable
helpers with nothing to own.

## Boundaries

The type that crosses a process or runtime copies facts out and
stops. It does not group, name, or assign domain meaning.

The domain type maps those facts and answers lookup. It never loads
the external runtime.

The app wires paths, adapters, and the entry point. It does not
regroup what the domain owns, and it does not parse a second time for
a view.

## Collaborators

A process or disk boundary is a named role. The host owns the
interface. The name is the role.

A wrapper whose method is a thin pass-through to the language's
filesystem is not a role. Disk I/O goes through the filesystem port
the host already has. If a member is missing, add it on the port.
Do not call the language's raw file APIs beside a port that already
has the member.

An environment port (args, version, app-data) stays in the app. It is
not a collaborator of a parser or catalog.

A probe that only exists on the machine stays on the real disk. The
factory maps those facts into the domain type and caches. The factory
does not take the domain list pre-mapped so a test can skip the
mapper.

Do not inject a function or a lambda as a collaborator. That designs
production so a test can pass an empty function and never name a
type.

A one-method interface is right only when that method is the role.
It is wrong when it is a lambda with a type name, or when two
interfaces split one disk.

Enablement belongs to the type that creates the capability. A
one-bool gate that polls another type is not a collaborator.

No second constructor, optional parameter, settable internal
callback, or test-only visibility whose only caller is a test. If the
host must supply a dependency, that type exists for the host.

## Comments

Comment new code. Do not leave a type or method mute.

Public and internal members get a summary that names the job. Private
methods get one line above the method.

Comments name the job. No restatement of the signature, no "this
method," no filler. If the comment needs a paragraph, the type is
doing too much.

## Tests are not a design input

Do not change production so tests compile. Tests mock the interfaces
the host already needed.

Domain facts take data: input and domain values. Do not mock the type
under test to prove what it returns. Do not add an empty-list or
always-on type to production for the test project.

A local lambda in a test is fine. A public function on the production
type is not.

Keep a test when it locks observable behavior that would otherwise
regress. One lock per fact. Updating a failing test is required.

Tests do not create temp files, skip on file existence, or touch the
real disk to avoid the port.

## Shape

Name: `Method_Action_Result` — three segments, single underscores.
Three sections, one blank line between them, no Arrange/Act/Assert
comments, no blank lines inside a section.

- Prepare builds inputs. Parameterized data does not replace Prepare
  when the method still has setup. No extra setup beyond parameters:
  Act and Assert only (one blank line).
- Act is one operation or one gesture. For a throw assertion, Act is
  the lambda, not the assertion.
- Assert is only assertions.
- Mixed scenarios are separate methods. Sequential setup stays in
  Prepare. The mutating call is Act.
- A Prepare callback is a local function at the end of Prepare.
  Production types do not get that lambda.
- Constants for unchanging locals. Other local functions at the end
  of the method.
