# Vortivax Logo Asset Structure

Version: 0.1  
Status: Draft  
Parent: LOGO-ARCHITECTURE.md

## 1. Purpose

Define the directory structure for organizing Vortivax logo source files, approved masters, and exported assets.

## 2. Planned Directory Structure

```text
assets/
└── logo/
    ├── source/
    │   ├── vortivax-symbol.svg
    │   └── vortivax-wordmark.svg
    │
    ├── master/
    │   ├── vortivax-primary.svg
    │   ├── vortivax-horizontal.svg
    │   └── vortivax-vertical.svg
    │
    ├── variations/
    │   ├── dark/
    │   ├── light/
    │   ├── monochrome/
    │   └── white/
    │
    ├── app-icon/
    │
    ├── favicon/
    │
    └── exports/
        ├── png/
        └── ico/
```

## 3. Directory Responsibilities

### source/

Editable original symbol and wordmark artwork.

### master/

Approved primary logo compositions.

### variations/

Approved color and background variations.

### app-icon/

Application-specific icon assets.

### favicon/

Browser identification assets.

### exports/

Generated raster and platform-specific files.

## 4. Source Protection

- Source artwork must remain editable.
- Master files must not be replaced by raster exports.
- Experimental versions must not overwrite approved assets.
- Major revisions should be documented.

## 5. Naming Rules

- Use lowercase filenames.
- Separate words with hyphens.
- Include variation suffixes when necessary.
- Avoid ambiguous names such as final-final or new-logo.

## 6. Implementation Status

Status: Planned.

This structure is a target architecture, not an instruction to create every directory immediately.

Directories will be created when their corresponding assets are ready.

## 7. Version History

v0.1: Initial logo asset structure established.
