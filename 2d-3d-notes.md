We have a few different scenarios:

- 2d model
- 3d model
- 3d model with `VOLUME` != `LENGTH^3`

The first two are straightforward to simulate.

They should also be straightforward to read/write as sbml, but currently we only do an inconsistent version of the last option when reading/writing to sbml.

## 2d model

- units of `AMOUNT`, `LENGTH`, `TIME`
- compartments are 2d, with units `LENGTH^2`
- membranes are 1d, with units `LENGTH`
- concentration units `AMOUNT` / `LENGTH^2`
- compartment reaction units: `AMOUNT` / `TIME` / `LENGTH^2`
- membrane reaction units: `AMOUNT` / `TIME` / `LENGTH`

## 3d model

- units of `AMOUNT`, `LENGTH`, `TIME`
- compartments are 3d, with units `LENGTH^3`
- membranes are 2d, with units `LENGTH^2`
- concentration units `AMOUNT` / `LENGTH^3`
- compartment reaction units: `AMOUNT` / `TIME` / `LENGTH^3`
- membrane reaction units: `AMOUNT` / `TIME` / `LENGTH^2`

The third one is a bit less clear, but let's assume it means this:

## 3d model with inconsistent volume units

- units of `AMOUNT`, `LENGTH`, `TIME`, `VOLUME`
- compartments are 3d, with units `VOLUME`: note *not* equal to `LENGTH^3`
- membranes are 2d, with units `LENGTH^2`
- concentration units `AMOUNT` / `VOLUME`
- compartment reaction units: `AMOUNT` / `TIME` / `VOLUME`
- membrane reaction units: `AMOUNT` / `TIME` / `LENGTH^2`

### simulation

We deal with this in two equivalent but different ways:
- DUNE: convert everything to AMOUNT / LENGTH^3
- Pixel: convert everythin to AMOUNT / VOLUME^3 (can only do this because we know the size of a pixel in the implementation) 

### sbml

We are totally inconsistent about this.