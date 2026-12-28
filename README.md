# Roner Rocha Moreno: portfolio

BIM, computational design and tool development for Revit.

**View the portfolio:** https://ron673.github.io/portafolio/

## What is here

- **An interactive parametric tower.** Change the twist, waist and panel count; the geometry is recomputed and panels
  whose warp exceeds the tolerance turn red. Written in JavaScript and Canvas 2D, with no libraries.
- **Complex geometry projects.** Belice II Bridge, Titans Nissan Stadium, 25022 Ferguson Slide and Villazón Hospital.
- **Modiq.** My suite of Revit plugins in C# and WPF.

## How the tower works

1. The plan is a superellipse; its radius varies with height (the waist) and each floor rotates along a smooth curve.
2. Each panel is a quadrilateral between two floors and two facade lines.
3. Warp is the distance from the fourth corner to the plane through the other three.
4. Above the allowed value, the panel cannot stay flat without adjustment, so it is flagged for review.

All the code is in [`index.html`](index.html).

## Modiq

The Modiq source is private because it is a product in development. I am happy to walk through it in an interview.

- C#, WPF and the Revit API, with one codebase for several versions.
- Automated tests.
- A custom MCP server that connects Revit to AI: the AI proposes and a person confirms.

## Contact

[roner673@gmail.com](mailto:roner673@gmail.com) · [LinkedIn](https://www.linkedin.com/in/roner-rocha-moreno/)

Project images belong to their respective owners and may not be reused.
