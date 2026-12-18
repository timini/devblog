---
title: "Lunatide: estimating how lunar gravity shifts your sleep"
date: 2026-12-18
kind: "Web app"
status: "Live"
summary: "An interactive observatory that computes local lunisolar gravimetric tides and estimates nightly sleep-onset shifts from the December 2026 PNAS study."
image: /images/lt-observatory.jpg
imageAlt: "Lunatide showing the live lunisolar gravimetric field, quadrupole tidal bulge and estimated sleep-onset shift for Seattle"
links:
  - label: "Live app"
    url: "https://timini.github.io/lunatide/"
  - label: "Repository"
    url: "https://github.com/timini/lunatide"
  - label: "PNAS paper"
    url: "https://www.pnas.org/doi/10.1073/pnas.2612981123"
---

Folk wisdom blames the full moon for restless nights, usually on the theory that a bright moon keeps people awake. A December 2026 *PNAS* paper by Guadalupe Rodríguez Ferrante, Horacio de la Iglesia and colleagues ([Sleep timing is associated with lunar gravity](https://www.pnas.org/doi/10.1073/pnas.2612981123)) cuts against that story. Across 12,597 nights of actigraphy from 201 people in Seattle and rural Indigenous Toba/Qom communities in northern Argentina—plus captive coppery titi monkeys shielded from natural moonlight—sleep onset consistently shifted **20 to 30 minutes later** around peaks in combined lunisolar gravity, recurring on a **~14.8-day semilunar cycle** at both the Full Moon and the pitch-dark New Moon.

Lunatide turns that finding into a live local calculator: pick your city (or use your browser coordinates), set your light environment and usual sleep schedule, and see the tidal physics and estimated sleep-onset shift for tonight and the next 30 days.

## Computing local tidal gravity

Instead of approximating the lunar cycle with a generic sine wave, Lunatide computes the actual vertical lunisolar tidal acceleration Δg(φ, λ, t) at your latitude and longitude using `astronomy-engine` ephemerides and Longman's (1959) tidal equations:

- **Real geometry and elastic Earth scaling.** True-of-date geocentric equatorial positions for the Moon and Sun are combined with your WGS84 geocentric radius, local sidereal time, and an elastic-Earth Love-number gravimetric factor (δ = 1.16) to output vertical tidal pull in microgals (µGal, where 1 µGal = 10<sup>−8</sup> m/s<sup>2</sup>—about 2.5 × 10<sup>−7</sup> *g* peak-to-trough).
- **Syzygy vs. quadrature.** When the Sun, Earth and Moon align at New or Full Moon, the lunar and solar quadrupole tides add constructively; at First and Last Quarter they partly cancel, dropping the 24-hour tidal swing into a calm neap trough.
- **Perigee and latitude effects.** Lunar distance modulates the pull between apogee and perigee, while equatorial latitudes (such as Quito) experience larger semidiurnal swings than high-latitude cities (such as Tromsø). All 24-hour night windows are aligned to the selected city's IANA timezone rather than the viewer's local clock.

## Gravity vs. moonlight

One of the stranger findings in the *PNAS* paper is that gravimetric synchronisation was stronger in light-polluted Seattle than in rural Toba/Qom communities, whereas in dark-sky rural settings evening moonlight still shortened sleep duration. Lunatide separates those two channels across three profiles—**Urban (Light-Polluted)**, **Suburban**, and **Rural (Dark Sky)**—calibrated against the local 30-day tidal amplitude range and evening lunar altitude after sunset.

![The 30-day semilunar forecast and 24-hour local tidal wave with shifted sleep window](/images/lt-forecast.jpg)

Clicking any night in the 30-day semilunar forecast updates the 24-hour tidal waveform, moonrise/moonset telemetry, and the overlaid usual vs. shifted sleep window.

## Visualisation and stack

Lunatide runs entirely in the browser as a static Vite, React and TypeScript app on GitHub Pages, with zero backend and zero external API keys:

- **Live 60fps Canvas observatory.** An **Orbital Gravity Field** view draws the Sun–Earth–Moon alignment and the live quadrupole tidal envelope stretching at syzygy and relaxing at quadrature, paired with a **Local Sky Dome** view showing tonight's Moon arc and vertical gravimetric flux.
- **Location lookup.** Includes 41 curated cities (with pinned presets for the *PNAS* Seattle urban and Formosa Toba/Qom rural cohorts), browser geolocation, and worldwide city search via the Open-Meteo geocoding API.
- **Physics checks.** Six Vitest unit tests verify the Seattle Δg span, New/Full syzygy vs. First Quarter neap amplitudes, equatorial vs. Arctic latitude scaling, and Urban vs. Rural sleep-model behaviour before every build deploys.

## Caveats

The underlying *PNAS* study reports population-level statistical associations across thousands of nights rather than a clinical predictor for any given individual, and the biological mechanism by which mammals might sense microgal-scale gravitational variations remains an open question. Lunatide is an exploratory visualisation of the paper's geophysical model, not medical or sleep advice.
