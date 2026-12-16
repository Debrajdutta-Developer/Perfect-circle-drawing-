# Perfect Circle Drawing Game

A browser-game concept in which players draw a circle with mouse or touch input and receive a score based on closure, roundness, and symmetry.

## Intended gameplay

- Draw on a digital canvas using pointer or touch input.
- Evaluate the drawn path against circle-like geometry.
- Display a score from 0 to 100.
- Clear the canvas and try again.

These are requirements documented in the product brief, not a claim that every gameplay feature is implemented in the current repository snapshot.

## Current repository status

The repository currently contains a product requirements document, styling/assets, and small TypeScript utility files. The HTML entry point references `src/main.tsx`, but that file is not present in the current repository tree. A root `package.json` and lockfile are also absent.

As a result, a reproducible local install, build, or playable demo cannot currently be documented. Treat this repository as an incomplete frontend source snapshot until the missing application entry point and build configuration are restored.

## Project files

- `prd.md`: gameplay and scoring requirements
- `index.html`: HTML shell
- `index.css`: global styles
- `index.ts`: shared option type
- `vite.config.ts`: Vite configuration
- `check.sh`: repository-specific static checks

## Privacy

The product brief previously contained direct personal contact details. Those details have been removed from the public project documentation. Do not commit personal phone numbers, private email addresses, identity documents, or credentials.
