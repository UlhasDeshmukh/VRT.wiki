Welcome to the VRT wiki!
# VRT
* Visual Software Testing

* Visual Regression Testing

* Visual Testing

* Perceptual Testing

* Perceptual Diff

## Definition's
* Visual Software Testing is the process of validating the visual aspects of an application’s User Interface (UI)

* Visual Testing is a quality assurance activity aimed to verify that a Graphical User Interface appears correctly to users

## Why?


* Verify that UI correctly displays on an ever-growing variety of web-browsers, screen resolutions, devices, and form-factors

* Growing complexity in web applications has increased the awareness that appearance to be tested in addition to the functionality

* To find visual bugs (e.g., font, layout, and rendering issues)

## Manual or Automated?

* Given the number of variables (e.g., web browsers, operating systems, screen resolutions, responsive design, internationalization, etc.) the nature of visual testing can be complex

* Manual visual testing is error prone

* Many are already doing it (and sharing)…

* Functional test automation tools are ill-suited for automating visual testing


## Approach or Workflow

1. Drive the application under test (AUT) and take a screenshot using any functional automation tool
2. Compare the screenshot with an initial "baseline" image by comparing images pixel wise or using image comparison libraries  
3. Report the differences
4. Update the baseline as needed

## Challenges

* Content Fragile

* DOM-unaware

* Bitmap comparison gives false positives

* Image comparison challenges such as

 * Anti-Aliasing

 * Brightness

 * Sub Pixel Shift

 * Moving elements

 * Images of different sizes

 * Dynamic content


## Ultimate Goal

**Plug in automated work flow using Continuous Integration servers as in the service of an iterative development workflow, to get closer to Continuous Delivery.**
