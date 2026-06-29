# MANIFEST.MF

## Purpose
Standard Java manifest file for the web application archive (WAR). Defines metadata and configuration for the packaged application.

## Contents

- **Manifest-Version**: `1.0` - Specifies the manifest file format version
- **Class-Path**: Empty - No additional classpath entries defined

## Usage

This file is automatically included in the WAR file under `META-INF/` when the application is packaged. The servlet container reads this file during deployment.

## Dependencies
None

## Notes
- This is a minimal manifest configuration
- Additional attributes can be added as needed (e.g., `Main-Class`, `Implementation-Version`, custom headers)
- The empty `Class-Path` indicates all dependencies are bundled within the WAR's `WEB-INF/lib` directory