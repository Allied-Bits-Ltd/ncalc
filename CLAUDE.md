# CLAUDE.md - NCalc Project Guide

## Project Overview

NCalc is a mathematical and logical expression evaluator library for .NET. It parses string expressions into an AST (Abstract Syntax Tree), then evaluates them using the Visitor pattern. The library supports sync/async evaluation, lambda compilation, DI integration, and an extensive set of built-in functions.

**Package ID**: `AlliedBits.NCalc`

## Build & Test

```bash
# Build the main library (multi-targeted: net472, netstandard2.0, net8.0, net9.0, net10.0, net11.0)
dotnet build src/NCalc/NCalc.csproj

# Run the full test suite (xUnit v3 on Microsoft.Testing.Platform, net10.0 and net11.0)
dotnet test test/NCalc.Tests/NCalc.Tests.csproj
dotnet test test/NCalc.Tests/NCalc.Tests.csproj -f net11.0

# Filter tests: pass Microsoft.Testing.Platform options after `--`
# (the VSTest-style `dotnet test --filter` is ignored and runs the whole suite)
dotnet test test/NCalc.Tests/NCalc.Tests.csproj -- --filter-trait "Category=Serialization"
dotnet test test/NCalc.Tests/NCalc.Tests.csproj -- --filter-method "*Pattern*"
dotnet test test/NCalc.Tests/NCalc.Tests.csproj -- --filter-class "NCalc.Tests.MathTests"

# Failed tests are not listed on the console; write an xUnit report to see them
# (bin/Debug/<tfm>/TestResults/r.xml)
dotnet test test/NCalc.Tests/NCalc.Tests.csproj -- --report-xunit --report-xunit-filename r.xml

# Force a clean rebuild (useful if build caching causes stale binaries)
dotnet build --no-incremental

# Run benchmarks
dotnet run --project test/NCalc.Benchmarks/NCalc.Benchmarks.csproj -c Release
```

## Project Structure

```
src/
  NCalc/                          # Core library (multi-targeted)
    Domain/                       # AST node types (LogicalExpression hierarchy)
    Visitors/                     # Visitor implementations (evaluation, serialization, extraction)
    Parser/                       # Parlot-based expression parser
    Helpers/                      # Static utilities (MathHelper, TypeHelper, etc.)
    Factories/                    # Factory interfaces and implementations
    Handlers/                     # Event handler delegates and args classes
    Cache/                        # WeakReference-based expression cache
    Exceptions/                   # NCalc-specific exception types
    Logging/                      # Default logger factory and source-generated log messages
    Reflection/                   # Reflection/LINQ helpers used by the lambda compiler
  Plugins/
    NCalc.MemoryCache/            # Microsoft.Extensions.Caching.Memory cache plugin
    NCalc.Antlr/                  # Alternative ANTLR-based parser plugin
targets/
  AlliedBits.NCalc.targets        # Packaged MSBuild targets (turns dynamic arithmetic off in trimmed apps)
test/
  NCalc.Tests/                    # Main test suite (net10.0, net11.0)
  NCalc.Tests.AOT/                # Subset of NCalc.Tests (linked sources) run without dynamic arithmetic
  NCalc.Benchmarks/               # BenchmarkDotNet performance tests
  NCalc.Play/                     # Playground/example project
```

## Architecture

### Expression Evaluation Flow

```
String Expression
    -> LogicalExpressionParser (Parlot)
    -> LogicalExpression AST (cached via ILogicalExpressionCache)
    -> EvaluationVisitor / AsyncEvaluationVisitor
    -> Result (object?)
```

### Visitor Pattern

All AST nodes inherit from `LogicalExpression`. Each node implements:
- `Accept<T>(ILogicalExpressionVisitor<T>)` for recursive evaluation
- `AcceptNoRecurse<T>(ILogicalExpressionNoRecurseVisitor<T>)` for stack-safe evaluation of deep expressions

**Visitor implementations** (4 evaluation variants must stay in sync):
- `EvaluationVisitor.cs` (sync recursive)
- `EvaluationVisitor.NoRecurse.cs` (sync non-recursive)
- `AsyncEvaluationVisitor.cs` (async recursive)
- `AsyncEvaluationVisitor.NoRecurse.cs` (async non-recursive)

When adding a new operator or type dispatch to evaluation, all 4 variants must be updated.

Other `ILogicalExpressionVisitor<T>` implementations that also need a case for a new node or operator:
- `LambdaExpressionVisitor` (compiles to LINQ expressions for `ToLambda`; runtime support in `LambdaRuntime*.cs`)
- `SerializationVisitor` (AST back to expression text, configured by `SerializationContext`)
- `ParameterExtractionVisitor`, `FunctionCallExtractionVisitor`, `FunctionDeclarationExtractionVisitor`

### AST Node Types

- **Values**: `ValueExpression`, `Identifier`
- **Operations**: `BinaryExpression` (38 `BinaryExpressionType` values incl. assignments, `WhileLoop`, `In`/`Like`, indexing), `UnaryExpression`, `TernaryExpression` (and its subclass `IfStatementExpression`)
- **Functions**: `FunctionCall`, `FunctionExpression` (user-defined function declarations)
- **Collections**: `LogicalExpressionList`, `VectorExpression` (declared in `Vector.cs`)
- **Special**: `ImaginaryNumberExpression` (in `ComplexNumber.cs`), `PercentExpression` (in `Percent.cs`), `ExpressionGroup`, `StatementSequence`

### JSON Serialization

- `LogicalExpression` is serialized polymorphically by `LogicalExpressionJsonConverter` (in `Domain/LogicalExpressionJsonConverter.cs`, guarded by `#if NET`), which writes a `"$type"` discriminator and keeps the options of list and statement-sequence nodes
- `ObjectValueJsonConverter` (in `Domain/ObjectValueJsonConverter.cs`) handles `ValueExpression.Value` (an `object?`), supporting scalars, BigDecimal, ComplexNumber, Vector, and collections
- BigDecimal serializes as `{"Mantissa": ..., "Exponent": ...}`
- ComplexNumber and Vector use a `{"$type": "TypeName", ...}` discriminator pattern
- Other scalars use `{"$type": "TypeName", "$value": "stringValue"}` tagged format

### Multi-Targeting & AOT

- **NCalc**: `net472`, `netstandard2.0`, `net8.0`, `net9.0`, `net10.0`, `net11.0`
- Native AOT and trimming are supported by the same assembly from net9.0 (`IsAotCompatible`): `ToLambda` and the lambda compiler are annotated `[RequiresDynamicCode]`/`[RequiresUnreferencedCode]`, and dynamic arithmetic (C# runtime binder, user-defined operators by reflection) is guarded by `DynamicArithmetic.IsDynamicCodeSupported && DynamicArithmetic.IsEnabled`; the switch `NCalc.DynamicArithmetic.IsSupported` is set to false in trimmed apps by `targets/AlliedBits.NCalc.targets`. Without dynamic arithmetic, `MathHelperOptions.AvoidDynamicFunctions` is true
- `NCalc.Tests.AOT` runs a subset of the tests with that switch off (and can be published with Native AOT); its `AOT_COMPILATION` symbol only skips tests
- `#if NET` guards modern .NET features (the System.Text.Json converters, `[JsonConstructor]`, etc.)
- `PolySharp` provides polyfills for `net472`/`netstandard2.0` targets

## Code Conventions

### Style
- 4-space indentation, Allman brace style
- File-scoped namespaces (`namespace NCalc.Domain;`) in new files; some older files (e.g. `Vector.cs`, `ComplexNumber.cs`, `Percent.cs`) still use block namespaces
- `System` usings first, then external packages, then internal NCalc namespaces
- Nullable reference types enabled project-wide (`<Nullable>enable</Nullable>`)
- `sealed` on domain/leaf classes
- Primary constructors (C# 12) used for simple AST nodes

### Naming
- Interfaces: `I*` prefix (e.g., `ILogicalExpressionVisitor`)
- Exceptions: `NCalc*` prefix (e.g., `NCalcException`)
- Options enums: `*Options` suffix with `[Flags]` and bit-shift notation
- Type alias `NCalcVector = NCalc.Domain.Vector` used where `System.Numerics` is also imported

### Helpers
- `MathHelper` handles arithmetic, comparison, type conversion with overflow protection
- `MathHelper.ConvertToBigDecimal(object)` is the safe way to convert a boxed numeric value to `BigDecimal` (all integer types, `BigInteger`, `float`/`double`/`decimal` and `BigDecimal`); use `MathHelper.DoubleToBigDecimal`/`DecimalToBigDecimal` rather than casts
- `MathHelperOptions` is a runtime-only struct (wraps `CultureInfo` + `ExpressionOptions`) that should NOT be serialized; visitors reconstruct it from `LogicalExpression.Options` and `LogicalExpression.CultureInfo`

## Testing

- **Framework**: xUnit v3 with `Microsoft.Testing.Platform`
- **Categories**: `[Trait("Category", "...")]` - Math, Serialization, Evaluations, Advanced, etc.
- **Test data**: `TheoryData<...>` subclasses in `test/NCalc.Tests/TestData/`
- **Base class**: `TestBase` provides the `CheckResult()` helper and the `BaseExpressionOptions` option set
- **Target frameworks**: tests run on both net10.0 and net11.0; failures can be TFM-specific (.NET 11 changed some numeric behaviour)
- **Cancellation**: Always use `TestContext.Current.CancellationToken` in test methods

## Key Dependencies

- **Parlot** - Parser combinator library for expression parsing
- **FastExpressionCompiler** - Lambda compilation (not available under Native AOT)
- **ExtendedNumerics.BigDecimal** - Arbitrary-precision decimal arithmetic
- **Roslynator** - Code analysis (warnings treated as errors)

## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- Before answering architecture or codebase questions, read graphify-out/GRAPH_REPORT.md for god nodes and community structure
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- For cross-module "how does X relate to Y" questions, prefer `graphify query "<question>"`, `graphify path "<A>" "<B>"`, or `graphify explain "<concept>"` over grep — these traverse the graph's EXTRACTED + INFERRED edges instead of scanning files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)
