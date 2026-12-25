# QrCode.Generator

The QrCode.Generator repository is a .NET solution that provides QR code generation through two independent projects: a WPF desktop application and an ASP.NET Core minimal Web API, both targeting .NET 10.0. Together they cover bookmarks, contact information, calendar events, payment codes (GiroCode), email, and WiFi configuration.

[![CI](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/ci.yml)
[![CD](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/cd.yml/badge.svg?branch=main)](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/cd.yml)
[![CodeQL](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/github-code-scanning/codeql/badge.svg?branch=main)](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/github-code-scanning/codeql)
[![Dependabot](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/dependabot/dependabot-updates/badge.svg?branch=main)](https://github.com/BoBoBaSs84/QrCode.Generator/actions/workflows/dependabot/dependabot-updates)

[![.NET](https://img.shields.io/badge/net10.0-5C2D91?logo=.NET&labelColor=gray)](https://github.com/BoBoBaSs84/QrCode.Generator)
[![C#](https://img.shields.io/badge/C%23-14.0-239120)](https://github.com/BoBoBaSs84/QrCode.Generator)
[![Issues](https://img.shields.io/github/issues/BoBoBaSs84/QrCode.Generator)](https://github.com/BoBoBaSs84/QrCode.Generator/issues)
[![Commit](https://img.shields.io/github/last-commit/BoBoBaSs84/QrCode.Generator)](https://github.com/BoBoBaSs84/QrCode.Generator/commits/main/)
[![RepoSize](https://img.shields.io/github/repo-size/BoBoBaSs84/QrCode.Generator)](https://github.com/BoBoBaSs84/QrCode.Generator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/BoBoBaSs84/QrCode.Generator)](https://github.com/BoBoBaSs84/QrCode.Generator/releases/latest)
[![Container](https://img.shields.io/badge/ghcr.io-QrCode.Generator-2496ED?logo=docker&logoColor=white)](https://github.com/BoBoBaSs84/QrCode.Generator/pkgs/container/QrCode.Generator)

## 📁 Projects

### 🖥️ QrCode.Generator (WPF Desktop Application)

This project is a Windows Presentation Foundation (WPF) application that offers a graphical user interface for generating and exporting QR codes.

**Technical Details:**

- **Target Framework:** .NET 10.0 (`net10.0-windows`)
- **Output Type:** WinExe (Windows desktop application)
- **UI Technology:** WPF with XAML
- **Architecture:** MVVM pattern with dependency injection (Generic Host)
- **Deployment:** Single-file publish enabled, includes application icon

**Features:**

- Interactive interface for generating QR codes of various types
- Preview, copy to clipboard, and export of QR codes (BMP, PNG, JPEG, SVG, PDF)
- Support for contact (VCard), event, GiroCode, and WiFi QR codes
- Load and save input as JSON templates

**Dependencies:**

- BB84.Extensions
- BB84.Notifications
- DotNetProjects.Extended.Wpf.Toolkit
- Microsoft.Extensions.Hosting
- QRCoder
- QRCoder.Xaml

**Structure:**

- **Controls:** WPF user controls per QR code type
- **Converters:** JSON converters (e.g. colors for templates)
- **Extensions:** Service registration and helper extensions
- **Interfaces:** Service, provider, and view model abstractions
- **Models:** Validatable data models for QR code content
- **Provider:** File system access abstraction
- **Services:** QR code generation, export, template, navigation, and logging services
- **ViewModels:** MVVM data binding and logic
- **Windows:** Main application window

### 🌐 QR-Code.API (ASP.NET Core Web API)

This project exposes QR code generation functionality via a RESTful API, suitable for integration with other systems and automation.

**Technical Details:**

- **Target Framework:** .NET 10.0
- **Type:** ASP.NET Core minimal API
- **Documentation:** Integrated OpenAPI/Swagger (Swagger UI at `/swagger`)
- **Performance:** Concurrent and server garbage collection enabled

**Features:**

- POST endpoints for generating QR codes for bookmarks, contacts, events, GiroCode, mail, and WiFi
- Selectable output format (BMP, PNG, JPEG, SVG, PDF) and custom foreground/background colors
- OpenAPI/Swagger documentation for easy integration

**Dependencies:**

- BB84.Extensions
- Microsoft.OpenApi
- QRCoder
- Swashbuckle.AspNetCore
- Swashbuckle.AspNetCore.Annotations

**Endpoints:**

- `/bookmark` - Generate bookmark QR codes
- `/contact` - Generate contact QR codes (VCard)
- `/event` - Generate event QR codes
- `/giro` - Generate payment QR codes (GiroCode)
- `/mail` - Generate mail QR codes
- `/wifi` - Generate WiFi configuration QR codes

**Structure:**

- **Abstractions:** Interface definitions for services
- **Common:** Endpoint routes, names, and OpenAPI descriptions
- **Contracts:** Request models
- **Enumerators:** Export types
- **Extensions:** Service registration, endpoint mapping, and Swagger configuration
- **Services:** Core QR code generation logic

### 🧪 QrCode.GeneratorTests

Unit tests for the WPF desktop application, built on MSTest.Sdk with Microsoft.Testing.Platform, FluentAssertions, and Moq. The Web API has no test project.

## 🛠️ Development Environment

- **Requirements:** .NET 10.0 SDK (pinned in `global.json`), Visual Studio 2026 or newer, Windows OS for WPF development
- **Platform:** The solution builds for x64 only (`Directory.Build.props`)
- **Packages:** Versions are managed centrally in `Directory.Packages.props`
- **Versioning:** Version numbers are derived from the build date

**Build and Test:**

```pwsh
dotnet restore QrCode.Generator.slnx
dotnet build QrCode.Generator.slnx -c Release --no-restore
dotnet test QrCode.Generator.slnx -c Release --no-build
```

**CI/CD:**

- **CI** (`ci.yml`): restores, builds, and tests in Release on every push and pull request to `main`.
- **CD** (`cd.yml`): runs on version tags (`v*.*.*.*`), publishes the WPF app as a `win-x64` zip to a GitHub release, and pushes the API image to `ghcr.io`.

## 🚀 Usage

- **Desktop Application:** Download the latest `win-x64` release, or run `dotnet run --project src/QrCode.Generator`.
- **Web API:** Run `dotnet run --project src/QR-Code.API`, open the Swagger UI at `/swagger`, and send POST requests with a JSON body to receive the QR code as a file.

## 🐳 Docker Container

The repository supports containerization for the QR-Code.API project, allowing you to run the Web API in a consistent and isolated environment. Using Docker, you can easily deploy the API without worrying about local dependencies or configuration.

**Key Points:**

- The image is built with `mcr.microsoft.com/dotnet/sdk:10.0-alpine` and runs on `mcr.microsoft.com/dotnet/aspnet:10.0-alpine` as a non-root user.
- Prebuilt images are published to `ghcr.io/bobobass84/qrcode.generator` for each release (`latest` and version tags).
- Containerization ensures portability and simplifies deployment to cloud platforms or on-premises servers.
- The container exposes the API endpoints over HTTP, making integration straightforward.

**How to Build and Run:**

1. Make sure Docker is installed on your system.
2. Build the Docker image by running:

```pwsh
docker build -t qrcode-api .
```

3. Start the container with:

```pwsh
docker run -d -p 8080:8080 --name qrcode-api qrcode-api
```

Alternatively, use Docker Compose: `docker compose up --build`.

4. Access the API at `http://localhost:8080` and the Swagger UI at `http://localhost:8080/swagger`.

**Notes:**

- The WPF desktop application is not intended to run in a container, as it requires a Windows graphical environment.
- The API container is suitable for automated deployments, CI/CD pipelines, and cloud hosting.

For more details on customizing the container or environment variables, refer to the `Dockerfile`, `compose.yaml`, and `README.Docker.md` in the repository root.

## 🤝🏼 Contributing

Contributions are welcome! Please feel free to submit a Pull Request but see the [Conduct](CODE_OF_CONDUCT.md) first.

## ⚖️ License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Robert Peter Meyer (BoBoBaSs84)**

- GitHub: [@BoBoBaSs84](https://github.com/BoBoBaSs84)
- Repository: [QrCode.Generator](https://github.com/BoBoBaSs84/QrCode.Generator)

## 📋 Changelog

See [releases](https://github.com/BoBoBaSs84/QrCode.Generator/releases) for version history and changelog.
