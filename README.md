# Optional

Optional is a .NET library for **type-safe JSON Merge Patch models**. It adds an
**undefined** state to model properties, distinguishing a field the caller
did not send from an explicit `null` or a supplied value.

This is useful for partial-update requests: leave omitted fields unchanged, handle
explicit null according to your API contract, and validate or apply supplied values.
The library supports System.Text.Json, Newtonsoft.Json, FluentValidation, and
Swashbuckle.

It provides the types and serialization behavior for merge-patch input. Your
application controls validation, change logging, and application to the target;
Optional is not an automatic merge engine or database patching framework.

### JSON Merge Patch versus JSON Patch

There are two distinct standard formats for partial updates to JSON documents:

| Format | Payload | Media type |
| --- | --- | --- |
| JSON Merge Patch (RFC 7396, which supersedes RFC 7386) | An object describing the desired changes | `application/merge-patch+json` |
| JSON Patch (RFC 6902) | An array of operations such as `add`, `remove`, or `replace` | `application/json-patch+json` |

For example, a merge-patch payload can be `{"displayName":"Ada"}`, whereas a
JSON Patch payload can be `[{"op":"replace","path":"/displayName","value":"Ada"}]`.

**Optional is for the merge-patch approach.** Omitted properties mean no change,
and supplied values describe proposed updates. In standard JSON Merge Patch, null
removes a member, objects merge recursively, and arrays are replaced as a whole.
Optional preserves omission, null, and supplied values in typed models; your
application implements the corresponding behavior for its domain model. It does
not automatically enforce all RFC merge rules or configure an endpoint's media type.

Microsoft's ASP.NET Core JSON Patch support represents updates as a list of
operations, such as `replace` or `remove`, that are applied to a target through
`JsonPatchDocument<T>.ApplyTo`. Calling `ApplyTo` mutates the target; simply receiving
a JSON Patch document does not automatically apply it.

Optional instead deserializes supplied fields into a typed service model without
changing the existing document. Your code can inspect each field, validate the
proposed change against the current state, and prepare change-log entries before
applying anything. This makes a **check, validate, record, then apply** workflow
explicit. Optional does not perform those steps automatically or guarantee atomicity.

## Packages

| Package | Purpose |
| --- | --- |
| `DeskDirector.Optional` | Optional types, mapping, and System.Text.Json support |
| `DeskDirector.Optional.NewtonsoftJson` | Newtonsoft.Json support |
| `DeskDirector.Optional.FluentValidation` | Validation rules for optional properties |
| `DeskDirector.Optional.AspNetCore` | Swashbuckle schema and serializer-contract support |

The current source targets .NET 10. See the project files for package versions and
dependency requirements.

Add the packages you need using your configured package source:

```powershell
dotnet add package DeskDirector.Optional
dotnet add package DeskDirector.Optional.NewtonsoftJson
dotnet add package DeskDirector.Optional.FluentValidation
dotnet add package DeskDirector.Optional.AspNetCore
```

Only the first package is needed for the System.Text.Json examples below.

## The three states

For a property declared as `Optional<string> Name`:

| JSON input | State | `IsSet()` | `HasValue(...)` | Typical partial-update meaning |
| --- | --- | --- | --- | --- |
| `{}` | `Undefined` | `false` | `false` | Leave the existing name unchanged |
| `{"name":null}` | `Null` | `true` | `false` | Clear the name, or reject if clearing is not allowed |
| `{"name":"Ada"}` | `HasValue` | `true` | `true` | Set the name to `"Ada"` |

`default(Optional<T>)` is undefined. Zero, false, and an empty string are supplied
values. Do not initialize request properties to a supplied value if omission must
remain distinguishable.

```csharp
using DeskDirector.Text.Json;

Optional<string> omitted = default;
Optional<string> cleared = Optional<string>.Null;
Optional<string> supplied = "Ada";
Optional<int> zero = Optional<int>.WithValue(0);
```

`new Optional<string>(null)` also represents explicit null. `WithValue` rejects null.

### Inspecting a value

Normally, check `IsUndefined()` first to skip omitted fields, then use `HasValue()`
to distinguish a supplied non-null value from explicit null:

```csharp
if (!request.Name.IsUndefined())
{
    if (request.Name.HasValue(out string? name))
    {
        // Validate the proposed name and compare it with the existing name.
        Console.WriteLine($"Supplied name: {name}");
    }
    else
    {
        // Explicit null: validate whether clearing the name is allowed.
        Console.WriteLine("The caller requested a null name.");
    }
}
```

`IsSet(out ...)` is a convenient alternative for filtering out undefined fields,
but a `true` result does not guarantee a non-null output:

```csharp
if (request.Name.IsSet(out string? name))
{
    // name may be null. Validate it before applying the change.
    Console.WriteLine(name is null ? "Explicit null" : $"Supplied name: {name}");
}
```

These fragments assume `request` is a service model with an `Optional<string>` name
property. Authorization, validation, comparison, change logging, application, and
saving are the application's responsibility.

Do not inspect `Value` alone: null and undefined both expose a default value.
For `Optional<int>`, `IsSet(out int value)` returns `true` for explicit null but
sets `value` to `0`. To reject clearing a non-nullable field, check `IsNull()` first
or use validation. For a nullable destination, use `Optional<int?>` when you want
`IsSet(out int? value)` to carry an explicit null through to the assignment.

## System.Text.Json

Converters are attached to the optional types. Configure
`OptionalJsonTypeInfoResolver` to **omit undefined object properties when writing**.
Reading an omitted property leaves a default-initialized optional property undefined.

```csharp
using System;
using System.Text.Json;
using DeskDirector.Text.Json;

JsonSerializerOptions options = new(JsonSerializerDefaults.Web)
{
    TypeInfoResolver = new OptionalJsonTypeInfoResolver()
};

UpdateProfileRequest request = JsonSerializer.Deserialize<UpdateProfileRequest>(
    """{"displayName":null,"enabled":false,"tags":[]}""",
    options
) ?? throw new InvalidOperationException("Expected an update request.");

Console.WriteLine(request.DisplayName.IsNull()); // True
Console.WriteLine(request.Enabled.IsSet());      // True
Console.WriteLine(request.Tags.IsSet());         // True
Console.WriteLine(request.Age.IsUndefined());    // True

string json = JsonSerializer.Serialize(request, options);
// {"displayName":null,"enabled":false,"tags":[]}

public sealed class UpdateProfileRequest
{
    public Optional<string> DisplayName { get; set; }

    public Optional<bool> Enabled { get; set; }

    public Optional<int?> Age { get; set; }

    public OptionalCollection<string> Tags { get; set; }
}
```

Without the resolver, serializing an undefined optional property throws rather than
writing null. The resolver omits object properties, not root values, dictionary
entries, or array elements: do not serialize an undefined optional in those positions.

The resolver is based on `DefaultJsonTypeInfoResolver` and reflection. If your
application already customizes JSON metadata, integrate the optional
`ShouldSerialize` behavior with that configuration rather than blindly replacing it.
Do not assume the resolver works with source-generated metadata or Native AOT.
Avoid null-ignoring settings for partial-update payloads when explicit null must
survive serialization.

### ASP.NET Core JSON configuration

For MVC controllers:

```csharp
using DeskDirector.Text.Json;
using Microsoft.Extensions.DependencyInjection;

builder.Services.AddControllers().AddJsonOptions(options =>
{
    options.JsonSerializerOptions.TypeInfoResolver = new OptionalJsonTypeInfoResolver();
});
```

For minimal APIs:

```csharp
using DeskDirector.Text.Json;
using Microsoft.Extensions.DependencyInjection;

builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolver = new OptionalJsonTypeInfoResolver();
});
```

These are different option registrations; configure the pipeline your endpoints use.
The ASP.NET Core companion package configures Swagger support, not these JSON options.

## Newtonsoft.Json

Install `DeskDirector.Optional.NewtonsoftJson`, then configure both the contract
resolver and converters:

```csharp
using System;
using DeskDirector.Text.Json.NewtonsoftJson;
using Newtonsoft.Json;

JsonSerializerSettings settings = new JsonSerializerSettings
{
    ContractResolver = new OptionalContractResolver()
}.AppendIOptionalConverters();

UpdateProfileRequest request = JsonConvert.DeserializeObject<UpdateProfileRequest>(
    """{"displayName":null,"enabled":false}""",
    settings
) ?? throw new InvalidOperationException("Expected an update request.");

string json = JsonConvert.SerializeObject(request, settings);
// {"displayName":null,"enabled":false}
```

This example reuses `UpdateProfileRequest` above. The resolver uses camel-case
property names by default and omits undefined optional properties. If you have an
existing contract resolver, review its custom behavior before replacing it; copying
its naming strategy is not the same as preserving all its overrides.

## Collections and mapping

`OptionalCollection<T>` wraps an `IReadOnlyCollection<T>`:

```csharp
using DeskDirector.Text.Json;

OptionalCollection<string> omitted = default;
OptionalCollection<string> cleared = OptionalCollection<string>.Null;
OptionalCollection<string> empty = new(Array.Empty<string>());
OptionalCollection<string> supplied = new(new[] { "support", "admin" });
```

An omitted collection, explicit null, and `[]` are three different inputs. An application
can interpret `[]` as replacing a collection with an empty one, but that policy is
not imposed by Optional. Null and undefined collections both enumerate as empty;
use state inspection before making update decisions.

`Map` transforms supplied values while preserving undefined and null:

```csharp
Optional<string> name = "Ada";
Optional<int> length = name.Map(value => value.Length);

OptionalCollection<string> tags = new(new[] { "support", "admin" });
OptionalCollection<string> normalized = tags.Map(value => value.ToUpperInvariant());
```

The mapper is not called for undefined or null. Scalar `Map` throws if the mapper
returns null; collection mapping does not enforce that individual mapped elements
are non-null.

## FluentValidation

Install `DeskDirector.Optional.FluentValidation` and import its extension namespace:

```csharp
using DeskDirector.Text.Json.Validation;
using FluentValidation;

public sealed class UpdateProfileRequestValidator : AbstractValidator<UpdateProfileRequest>
{
    public UpdateProfileRequestValidator()
    {
        RuleFor(request => request.DisplayName)
            .NotNull()
            .MaximumLength(100);
    }
}
```

Here, the optional `NotNull()` rule allows omission but rejects explicit null.
It does **not** require the caller to send the field. To require presence, add an
explicit rule such as:

```csharp
RuleFor(request => request.DisplayName)
    .Must(value => value.IsSet())
    .WithMessage("Display name must be supplied.");
```

That presence rule still allows explicit null; combine it with `NotNull()` if needed.
Use the optional-specific rules rather than treating the wrapper as an ordinary
value. The package includes string, range, collection-count, membership, email,
URI, and regex rules. Its `SetValidator` overload for `Optional<T>` runs the child
validator only when there is a supplied non-null value; add a separate null rule
when clearing the child is forbidden.

## Swagger / OpenAPI

Install `DeskDirector.Optional.AspNetCore` and register support after Swashbuckle:

```csharp
using DeskDirector.Text.Json.AspNetCore;
using Microsoft.Extensions.DependencyInjection;

builder.Services.AddSwaggerGen(options =>
{
    options.SchemaFilter<OptionalSchemaFilter>();
});
builder.Services.AddSwaggerGenOptionalTypeSupport();
```

This describes optional properties using their underlying types rather than exposing
the wrapper's implementation. Use `[DeskDirector.Text.Json.Nullable]` on a model
property when its schema should explicitly allow null. The attribute affects schema
generation; it does not validate input or change the optional state.

## Validating and applying updates

Keep checking a proposed change separate from applying it. For example, this method
checks a required display name and reports whether an assignment would change it,
without mutating a document:

```csharp
public static bool TryCheckDisplayName(
    Optional<string> proposed,
    string? current,
    out string? replacement,
    out string? error)
{
    replacement = null;
    error = null;

    if (proposed.IsUndefined())
    {
        return false;
    }

    if (!proposed.HasValue(out string? displayName))
    {
        error = "Display name cannot be null.";
        return false;
    }

    if (String.IsNullOrWhiteSpace(displayName))
    {
        error = "Display name cannot be empty.";
        return false;
    }

    if (String.Equals(current, displayName, StringComparison.Ordinal))
    {
        return false;
    }

    replacement = displayName;
    return true;
}
```

The caller must inspect `error` even when the method returns false: omission and an
unchanged value are no-ops, but invalid supplied input is a validation failure.
The null-rejection policy is specific to this example; nullable fields may allow
clearing instead.

For a request with multiple fields:

1. Skip undefined fields and validate each supplied value or explicit null, including
   authorization and any checks against the existing document.
2. Collect proposed changes and their old/new values without mutating the document.
   Complete fallible asynchronous checks before applying changes where practical.
3. If any check fails, return meaningful validation errors without applying the plan.
4. Apply the accepted changes and persist them using the application's transaction
   and concurrency policy. Prepare log entries during checking, but distinguish
   proposed changes from successfully persisted changes when recording the outcome.

For child models, define whether a supplied object merges or replaces the existing
child, what explicit null means, and what happens if the existing child is absent.
Optional preserves the input states; it does not recursively merge objects, save
documents, or roll back changes.

## Development

The solution uses xUnit. With the .NET SDK and dependencies available:

```powershell
dotnet test Optional.sln
```

Tests are organized under `tests` by library. System.Text.Json and Newtonsoft.Json
serialization examples are both covered in `tests/Optional.NewtonsoftJson.Tests`.

## License

[MIT](LICENSE).