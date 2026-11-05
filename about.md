# About

The Home Automator ZA framework started as my personal ESPHome package framework.
It grew out of the problems I faced with the monolithic YAML approach I learned
when starting with ESPHome.

As my number of devices grew, a small change in ESPHome meant copying YAML code
across multiple files and testing each device one at a time. It became an
administrative nightmare.

Luckily, ESPHome packages offered a better way to keep board settings,
networking, sensors, displays, and shared behaviour in reusable files.

In many cases, I could make a shared change in one place, then test it on the
affected device configurations before deploying.

I eventually started sharing these techniques on my
[Home Automator ZA YouTube channel](https://www.youtube.com/@homeautomatorza).

In 2026, I decided to rebuild, reorganise and document that work into four public
layers:

- reusable board, common, peripheral, and sensor packages
- clean boilerplate device files
- focused learning samples
- cookbook projects with their own evidence and troubleshooting notes

## How The Public Work Is Built

Most of the recipes come from builds for my own home, friends or family. But
these personal projects are not treated as public examples merely because they
work once.

A useful public project needs portable configuration, documented hardware,
clear setup steps, and validation notes that say what was actually checked.

As part of the rebuild, I'm bringing each recipe up to this standard, with any
outstanding work clearly marked.

Some modules may still be in beta or awaiting hardware tests. That status is
part of the documentation, not something to hide. See [Validation](validation)
before choosing a package for an installed device.

## Home Automator ZA

The repository remains useful on its own; videos may add build context where a
project has one.
