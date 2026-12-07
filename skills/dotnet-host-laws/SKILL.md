---
name: dotnet-host-laws
description: C# host laws on top of the general host laws — Roslyn editorconfig, Directory.Build.props, HanumanInstitute.Validators, xunit.v3 executable tests, view seen not specced. Use when writing or changing C#, when creating a project or solution, when adding a type, a disk or process port, an xUnit fact, or a view, and when the user runs /dotnet-host-laws.
---

# .NET host laws

These laws sit on top of the general host laws. A type still does one
job. Collaborators remain named roles at real boundaries. Tests remain
observers. The view is seen. Markup is not a spec.

Read the project first. These laws keep shape. They do not import
another app's types.

## New solutions

A new solution takes these decisions once, at the root. An existing
solution keeps the files it already has.

Copy the Roslyn `.editorconfig` from
https://github.com/dotnet/roslyn/blob/main/.editorconfig and save it
beside the solution file. Fetch the raw file, not the GitHub page.
Do not write a shorter one, and do not add a second `.editorconfig`
under a project. Generated code follows that file. These host laws
still win where they are more specific.

`Directory.Build.props` beside the solution file holds the shared
properties. Do not repeat them in each project. Set
`TargetFramework` to the newest .NET installed on the machine. Do not
copy a version from this skill.

```xml
<Project>
  <PropertyGroup>
    <LangVersion>default</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

`HanumanInstitute.Validators` is highly recommended. Most projects
reference it. Skip it only when the project checks nothing. A test
project references `xunit.v3` and is an executable. It does not use
the VSTest SDK. `RootNamespace` comes from the project. Do not invent
one.

Each project has one `Usings.cs` of explicit `global using` lines.
`HanumanInstitute.Validators` is one of them when that package is
referenced. Do not import through the SDK.

## Types

Leave `sealed` off a class or record. Add it only when that type's
job forbids a subclass. Do not seal types as a default, and do not
sweep existing types to add it.

Prefer a typed class or record over a tuple. A tuple only where it
clearly reads better, usually local.

## Async

Do not call async from a sync method; blocking on a task can
deadlock. Make the caller async.

## Collaborators

`System.IO` stays for values the port cannot name (`IOException`,
`FileMode`, `SearchOption`). Qualify them `System.IO.` so they stay
visible. Leave implicit usings as the project set them. Do not strip
a namespace from them to hunt leftovers.

Do not inject `Func<>` or a `delegate` as a collaborator.

No second constructor, optional parameter, settable internal
callback, or `InternalsVisibleTo` whose only caller is a test.

## Comments

Public and internal members get an XML `summary` of at least three
`///` lines (opening tag, body, closing tag). Break the summary body;
do not cram one long sentence on a single `///`. Private methods get
one `//` line above the method. No XML on private members.

`returns` is one `///` line. It names the result. It does not explain
how the result is chosen.

`remarks` is rare. Use it only when the contract cannot be said in
the summary. Do not use it to describe how an implementation works.

A member that throws documents each exception with `exception`, one
`///` line, naming when it is thrown.

## Validation

When the project references `HanumanInstitute.Validators`, call
`value.CheckNotNull()`. Not `Check.NotNull(value)`. `name` is filled
by `[CallerArgumentExpression]`. Do not pass `nameof`, a string, or
the `name` argument.

```csharp
_catalog = catalog.CheckNotNull();
name.CheckNotNullOrEmpty();
count.CheckRange(min: 0);
```

Pass the parameter expression. A local copied first is the name that
gets captured. `ThrowArgumentNullOrEmpty` takes a name. Do not use it.

Do not invent argument checks, `ArgumentNullException` walls, or a
local `Ensure` helper when these extensions cover the case.

## Nullable values

Read a nullable value on the member. Check `.HasValue`. Pass `.Value`
at the use. Do not bind a local.

```csharp
if (entry.OptionalDecider.HasValue)
{
    Apply(entry.OptionalDecider.Value);
}
```

## Conditional expressions

When the body only chooses a value or a throw, write one `? :`
expression. Nest it. Break after each `:`.

```csharp
return mode == MessageBoxMode.Popup ? msgBox.ShowAsPopupAsync(owner) :
    owner is Window window ? msgBox.ShowWindowDialogAsync(window) :
    throw new InvalidCastException("Owner must be of type Window.");
```

Do not expand that into separate `if` blocks that each `return` or
`throw`. A branch that runs statements stays an `if`. The nullable
`.HasValue` check above is one of those.

## Tests are not a design input

Moq belongs at the ports the host already needed.

## UI tests

Default: none. Do not open a window. Do not walk the visual tree.

Markup, labels, chrome, and command wiring by control name live in
the view. Look at the view. If the change is markup, there is no
test.

A headless UI test is allowed only when a user gesture produces a
state change that cannot be seen from the view-model, helper, or
converter. Coordinates may aim a click. They are not the expected
value. Assert that outcome. Do not add a second UI test for a command
already covered from the view-model.

## Shape

```csharp
[Fact]
public void Parse_ValidInput_ReturnsValue()
{
    const string text = "example";

    var result = Parse(text);

    Assert.Equal("example", result);
}
```

A throw test keeps the same three sections. Act is the lambda, not
the assertion:

```csharp
[Fact]
public void Parse_EmptyInput_Throws()
{
    const string text = "";

    var act = () => Parse(text);

    Assert.Throws<ArgumentException>(act);
}
```

- Prepare builds inputs. `[InlineData]` does not replace Prepare when
  the method still has setup. No extra setup beyond parameters: Act
  and Assert only (one blank line).
- Act is one operation or one gesture. For `Assert.Throws`, Act is
  `var act = () => ...`. Do not put `Assert.Throws` in Act.
- Assert is only assertions.
- Mixed scenarios are separate methods. Sequential setup stays in
  Prepare. The mutating call is Act.
- `try` / `finally` and `Assert.SkipWhen` wrap the three sections.
- A Prepare callback is a local function at the end of Prepare.
  Production types do not get that lambda. Moq `Returns` may.
- `const` for unchanging locals. Other local functions at the end of
  the method.
- A dispatcher flush belongs with the act that needs a layout pass.

## Headless and run

A UI-thread fact is for a window, asset loader, or dispatcher object.
It is not permission to inspect markup. Do not mix UI-thread facts
and a headless session dispatch in the same test project.

Tests that never touch the UI framework stay `[Fact]` / `[Theory]`
and do not touch the dispatcher. Build the app before UI tests.
UI tests need `-parallel none` when the dispatcher is not thread-safe.

When the suite is an xunit.v3 executable, `dotnet test` and VSTest
are unsupported:

```bash
dotnet build Path/To.Tests.csproj
dotnet Path/To.Tests/bin/Debug/<tfm>/To.Tests.dll
```

`-class` is the fully qualified type name. `-class` and `-method`
together are AND.