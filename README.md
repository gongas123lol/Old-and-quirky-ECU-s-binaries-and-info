# Old and Quirky ECU Binaries and Info

A community collection of ECU binaries from different cars, built to support shared research and the development of XDFs and other definition files for vehicles that have been overlooked or left behind by mainstream tuning tools.

Many older and less common cars still have enthusiastic owners, but little accessible documentation for their engine management systems. This project aims to bring scattered binaries, findings, and knowledge together so that work on these "forgotten" cars can move forward as a shared effort.

## Project goals

- Collect and preserve ECU binaries from a variety of makes and models.
- Develop, improve, and share XDFs and other ECU definition files.
- Document maps, axes, scalings, offsets, checksums, and other useful findings as they are identified.
- Make research easier to reproduce and build upon.
- Help enthusiasts collaborate instead of starting from scratch on their own.

## Current collection

The repository currently contains binaries in the following folders:

- **Honda**
- **Mercedes**, including the W202 C220
- **Volvo**, including the 940

Files are grouped by manufacturer, with model folders where available. The collection can grow to include more vehicles, ECU variants, supporting documentation, and definition files as contributors share their work.

## Contributing

Contributions are welcome at every stage: an original ECU dump, a partial definition, a confirmed map location, or a useful technical observation can all help move the project forward.

When adding a binary, include as much identifying information as possible:

- Vehicle make, model, year, and engine.
- ECU manufacturer, family, and part number.
- Hardware and software identifiers, where available.
- Whether the file is an original dump or a modified binary.
- How the dump was obtained, its size, and any known limitations.

When contributing an XDF or another definition file, identify the exact binary or software version it targets. Describe the evidence behind map addresses, axes, units, and scaling, and clearly distinguish verified findings from assumptions or work in progress.

Keep original dumps separate from modified versions and document changes so that others can understand and reproduce the work. If some details are unknown, say so rather than guessing.

## A shared effort

The goal is to make these ECUs easier to understand and give overlooked cars better community support. You do not need a complete definition file to contribute: small, well-documented discoveries are valuable building blocks.

Having a binary in this repository does not mean that a matching definition file is available or that its contents have been validated. Compatibility and research status should be documented for each file as the project develops.
