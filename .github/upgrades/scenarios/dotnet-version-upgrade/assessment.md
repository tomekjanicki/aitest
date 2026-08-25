# Projects and dependencies analysis

This document provides a comprehensive overview of the projects and their dependencies in the context of upgrading to .NETCoreApp,Version=v10.0.

## Table of Contents

- [Executive Summary](#executive-Summary)
  - [Highlevel Metrics](#highlevel-metrics)
  - [Projects Compatibility](#projects-compatibility)
  - [Package Compatibility](#package-compatibility)
  - [API Compatibility](#api-compatibility)
  - [Binding Redirect Configuration](#binding-redirect-configuration)
- [Aggregate NuGet packages details](#aggregate-nuget-packages-details)
- [Top API Migration Challenges](#top-api-migration-challenges)
  - [Technologies and Features](#technologies-and-features)
  - [Most Frequent API Issues](#most-frequent-api-issues)
- [Projects Relationship Graph](#projects-relationship-graph)
- [Project Details](#project-details)

  - [PocWebApplication\PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj)


## Executive Summary

### Highlevel Metrics

| Metric | Count | Status |
| :--- | :---: | :--- |
| Total Projects | 1 | All require upgrade |
| Total NuGet Packages | 14 | 5 need upgrade |
| Total Code Files | 12 |  |
| Total Code Files with Incidents | 8 |  |
| Total Lines of Code | 248 |  |
| Total Number of Issues | 92 |  |
| Estimated LOC to modify | 66+ | at least 26,6% of codebase |

### Projects Compatibility

| Project | Target Framework | Difficulty | Package Issues | API Issues | Binding Issues | Est. LOC Impact | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| [PocWebApplication\PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | net48 | 🔴 High | 13 | 66 | 4 | 66+ | Wap, Sdk Style = False |

### Package Compatibility

| Status | Count | Percentage |
| :--- | :---: | :---: |
| ✅ Compatible | 9 | 64,3% |
| ⚠️ Incompatible | 2 | 14,3% |
| 🔄 Upgrade Recommended | 3 | 21,4% |
| ***Total NuGet Packages*** | ***14*** | ***100%*** |

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 64 | High - Require code changes |
| 🟡 Source Incompatible | 2 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 17 |  |
| ***Total APIs Analyzed*** | ***83*** |  |

### Binding Redirect Configuration

| Severity | Count | Description |
| :--- | :---: | :--- |
| 🔴Mandatory | 2 | Must be fixed to avoid runtime failures |
| 🟡Potential | 2 | May cause issues in certain scenarios |
| ***Total Binding Issues*** | ***4*** | ***Across 1 project(s)*** |

## Aggregate NuGet packages details

| Package | Current Version | Suggested Version | Projects | Description |
| :--- | :---: | :---: | :--- | :--- |
| Antlr | 3.5.0.2 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Needs to be replaced with Replace with new package Antlr4=4.6.6 |
| bootstrap | 3.4.1 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | ✅Compatible |
| jQuery | 3.3.1 | 3.7.1 | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Pakiet NuGet zawiera lukę w zabezpieczeniach |
| jQuery.Validation | 1.17.0 | 1.21.0 | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Pakiet NuGet zawiera lukę w zabezpieczeniach |
| Microsoft.AspNet.Mvc | 5.2.7 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Funkcja pakietu NuGet jest dołączona do dokumentacji struktury |
| Microsoft.AspNet.Razor | 3.2.7 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Funkcja pakietu NuGet jest dołączona do dokumentacji struktury |
| Microsoft.AspNet.Web.Optimization | 1.1.3 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | ⚠️Pakiet NuGet jest niezgodny |
| Microsoft.AspNet.WebPages | 3.2.7 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Funkcja pakietu NuGet jest dołączona do dokumentacji struktury |
| Microsoft.CodeDom.Providers.DotNetCompilerPlatform | 2.0.0 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Funkcja pakietu NuGet jest dołączona do dokumentacji struktury |
| Microsoft.jQuery.Unobtrusive.Validation | 3.2.11 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | ⚠️Pakiet NuGet jest przestarzały |
| Microsoft.Web.Infrastructure | 1.0.0.0 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Funkcja pakietu NuGet jest dołączona do dokumentacji struktury |
| Modernizr | 2.8.3 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | ✅Compatible |
| Newtonsoft.Json | 11.0.1 | 13.0.4 | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | Rekomendowane jest uaktualnienie pakietu NuGet |
| WebGrease | 1.6.0 |  | [PocWebApplication.csproj](#pocwebapplicationpocwebapplicationcsproj) | ✅Compatible |

## Top API Migration Challenges

### Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |
| ASP.NET Framework (System.Web) | 66 | 100,0% | Legacy ASP.NET Framework APIs for web applications (System.Web.*) that don't exist in ASP.NET Core due to architectural differences. ASP.NET Core represents a complete redesign of the web framework. Migrate to ASP.NET Core equivalents or consider System.Web.Adapters package for compatibility. |

### Most Frequent API Issues

| API | Count | Percentage | Category |
| :--- | :---: | :---: | :--- |
| T:System.Web.Optimization.Bundle | 5 | 7,6% | Binary Incompatible |
| M:System.Web.Optimization.BundleCollection.Add(System.Web.Optimization.Bundle) | 5 | 7,6% | Binary Incompatible |
| T:System.Web.Optimization.ScriptBundle | 4 | 6,1% | Binary Incompatible |
| M:System.Web.Optimization.ScriptBundle.#ctor(System.String) | 4 | 6,1% | Binary Incompatible |
| M:System.Web.Optimization.Bundle.Include(System.String,System.Web.Optimization.IItemTransform[]) | 4 | 6,1% | Binary Incompatible |
| T:System.Web.Mvc.ActionResult | 3 | 4,5% | Binary Incompatible |
| T:System.Web.Mvc.ViewResult | 3 | 4,5% | Binary Incompatible |
| M:System.Web.Mvc.Controller.View | 3 | 4,5% | Binary Incompatible |
| T:System.Web.Mvc.UrlParameter | 3 | 4,5% | Binary Incompatible |
| P:System.Web.Mvc.ControllerBase.ViewBag | 2 | 3,0% | Binary Incompatible |
| T:System.Web.Optimization.BundleCollection | 2 | 3,0% | Binary Incompatible |
| T:System.Web.Routing.RouteCollection | 2 | 3,0% | Binary Incompatible |
| T:System.Web.Mvc.RouteCollectionExtensions | 2 | 3,0% | Binary Incompatible |
| T:System.Web.Mvc.GlobalFilterCollection | 2 | 3,0% | Binary Incompatible |
| M:System.Web.Mvc.Controller.#ctor | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Mvc.Controller | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Optimization.StyleBundle | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Optimization.StyleBundle.#ctor(System.String) | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Optimization.Bundle.Include(System.String[]) | 1 | 1,5% | Binary Incompatible |
| F:System.Web.Mvc.UrlParameter.Optional | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Routing.Route | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Mvc.RouteCollectionExtensions.MapRoute(System.Web.Routing.RouteCollection,System.String,System.String,System.Object) | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Mvc.RouteCollectionExtensions.IgnoreRoute(System.Web.Routing.RouteCollection,System.String) | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Optimization.BundleTable | 1 | 1,5% | Binary Incompatible |
| P:System.Web.Optimization.BundleTable.Bundles | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Routing.RouteTable | 1 | 1,5% | Binary Incompatible |
| P:System.Web.Routing.RouteTable.Routes | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Mvc.GlobalFilters | 1 | 1,5% | Binary Incompatible |
| P:System.Web.Mvc.GlobalFilters.Filters | 1 | 1,5% | Binary Incompatible |
| T:System.Web.Mvc.AreaRegistration | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Mvc.AreaRegistration.RegisterAllAreas | 1 | 1,5% | Binary Incompatible |
| M:System.Web.HttpApplication.#ctor | 1 | 1,5% | Source Incompatible |
| T:System.Web.HttpApplication | 1 | 1,5% | Source Incompatible |
| T:System.Web.Mvc.HandleErrorAttribute | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Mvc.HandleErrorAttribute.#ctor | 1 | 1,5% | Binary Incompatible |
| M:System.Web.Mvc.GlobalFilterCollection.Add(System.Object) | 1 | 1,5% | Binary Incompatible |

## Projects Relationship Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>⚙️&nbsp;PocWebApplication.csproj</b><br/><small>net48</small>"]
    click P1 "#pocwebapplicationpocwebapplicationcsproj"

```

## Project Details

<a id="pocwebapplicationpocwebapplicationcsproj"></a>
### PocWebApplication\PocWebApplication.csproj

#### Project Info

- **Current Target Framework:** net48
- **Proposed Target Framework:** net10.0
- **SDK-style**: False
- **Project Kind:** Wap
- **Dependencies**: 0
- **Dependants**: 0
- **Number of Files**: 45
- **Number of Files with Incidents**: 8
- **Lines of Code**: 248
- **Estimated LOC to modify**: 66+ (at least 26,6% of the project)

#### Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["PocWebApplication.csproj"]
        MAIN["<b>⚙️&nbsp;PocWebApplication.csproj</b><br/><small>net48</small>"]
        click MAIN "#pocwebapplicationpocwebapplicationcsproj"
    end

```

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 64 | High - Require code changes |
| 🟡 Source Incompatible | 2 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 17 |  |
| ***Total APIs Analyzed*** | ***83*** |  |

#### Binding Redirect Configuration

| Rule | Severity | Details | Recommendation |
| :--- | :---: | :--- | :--- |
| Missing binding redirect for referenced assembly | 🟡Potential | Manual redirects exist but none covers Microsoft.CodeDom.Providers.DotNetCompilerPlatform (referenced v2.0.0.0, package v2.0.0) | Add a binding redirect for the missing assembly. |
| Manual redirect conflicts with auto-generated version | 🔴Mandatory | Manual redirect for Newtonsoft.Json targets 11.0.0.0 but auto-generation would target 11.0.1 (MSB3836 conflict) | Remove the conflicting manual binding redirect or disable auto-generation. |
| Manual redirect conflicts with auto-generated version | 🔴Mandatory | Manual redirect for WebGrease targets 1.6.5135.21930 but auto-generation would target 1.6.0 (MSB3836 conflict) | Remove the conflicting manual binding redirect or disable auto-generation. |
| Binding redirect forces version downgrade | 🟡Potential | Binding redirect for Newtonsoft.Json targets 11.0.0.0 but package provides 11.0.1 | Update the binding redirect newVersion to match the version provided by the NuGet package. |

#### Project Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |
| ASP.NET Framework (System.Web) | 66 | 100,0% | Legacy ASP.NET Framework APIs for web applications (System.Web.*) that don't exist in ASP.NET Core due to architectural differences. ASP.NET Core represents a complete redesign of the web framework. Migrate to ASP.NET Core equivalents or consider System.Web.Adapters package for compatibility. |

