# Computing Stack

My version-controlled personal computing infrastructure.

## Purpose

This repository is the source of truth for my personal computing environment across:

- Windows
- Linux
- macOS
- Development environments
- Boot and recovery infrastructure
- Future servers and home lab systems

## Architecture

The computing stack is organized around three physical layers:

- BOOTKIT — boot, installation, recovery, and diagnostics
- DEVKIT — portable development environment and configuration
- RESERVE — offline backup and recovery

The Git repository itself is the source of truth. Physical devices are deployment, recovery, and backup layers built from this repository.

## Platforms

- Windows
- Linux
- macOS

## Philosophy

Build systems that are:

- Reproducible
- Version-controlled
- Documented
- Automated
- Portable
- Recoverable
