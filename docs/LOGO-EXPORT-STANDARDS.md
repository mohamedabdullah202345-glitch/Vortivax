# Vortivax Logo Export Standards

Version: 0.1  
Status: Draft  
Parent: LOGO-ARCHITECTURE.md

## 1. Purpose

Define consistent export requirements for all approved Vortivax logo assets.

## 2. Primary Format

SVG is the master format for all logo artwork.

Requirements:

- Scalable vector geometry.
- Transparent background when appropriate.
- Consistent viewBox.
- Clean and optimized markup.
- No unnecessary embedded raster images.
- Preserved proportions.

## 3. Secondary Formats

### PNG

Use for raster applications requiring transparent images.

Planned export sizes:

- 256 × 256
- 512 × 512
- 1024 × 1024
- Additional sizes when required by a product.

### ICO

Use for Windows desktop application icons and browser favicon compatibility where required.

### Other Formats

Additional formats may be introduced when a specific platform requires them.

## 4. Asset Variations

Export approved versions for:

- Full-color.
- Monochrome.
- White.
- Dark.
- Transparent backgrounds.
- Light and dark interface contexts.

## 5. Naming Convention

Use lowercase filenames and hyphens.

Examples:

- vortivax-symbol.svg
- vortivax-wordmark.svg
- vortivax-primary.svg
- vortivax-horizontal.svg
- vortivax-vertical.svg
- vortivax-app-icon.svg
- vortivax-favicon.ico

Variation suffixes should be consistent, such as:

- -dark
- -light
- -mono
- -white

## 6. Export Quality Control

Before approving an export, verify:

- Correct dimensions.
- Correct aspect ratio.
- Correct colors.
- Transparent background where required.
- No clipping or distortion.
- No unwanted whitespace.
- Correct file naming.
- Successful rendering in a browser.

## 7. Source Asset Protection

- Keep editable master artwork separate from exported assets.
- Never overwrite master artwork with a raster export.
- Preserve previous approved versions when making major revisions.
- Record significant export changes in the changelog.

## 8. Export Directory

Approved exports will be organized under:

assets/logo/

The editable master source should remain clearly identifiable.

## 9. Pending Decisions

Final export dimensions and platform-specific requirements will be confirmed after master logo approval.

## 10. Approval

Status: Draft.

No export is considered officially approved until the master logo has passed visual inspection.

## 11. Version History

v0.1: Initial logo export standards established.
