# SVG.NET Release Notes
The release versions are NuGet releases.

## Unreleased

#### Fixes

## [Version 2.4.0](https://www.nuget.org/packages/Svg/2.4.0)

#### Enhancements
  * allow relative paths for image URLs
  * improved path drawing performance
  * added XML Header to conform according to SVG spec ([PR #269](https://github.com/vvvv/SVG/pull/269))
  * added support for removing Byte Order Mark (BOM) ([PR #269](https://github.com/vvvv/SVG/pull/269))

### Infrastructure
  * added copy of license
  * added automatic unit test execution after check-in in AppVeyor

#### Fixes
  * fixed drawing of SvgFont objects
  * fixed adjustment if lengthAdjust='spacingAndGlyphs' (see [#373](https://github.com/vvvv/SVG/issues/373))
  * fixed SvgAttrribute reflection for .Net core
  * fixed default value for preserveAspectRatio attribute 
  * fixed path parsing mistaking 'E' as a command instead of an exponent
  * fixed image opacity
  * fixed usage of ms colortranslator class
  * fixed inproper use of UTF8Encoding
  * fixed runtime error after accessing added SvgText element (see [#332](https://github.com/vvvv/SVG/issues/332)) 
  * fixed rendering error due to invalid ColorBlend position
  * fixed inheriting text-anchor and baseline-shift attributes
  * prevent crashes on zero length segments or paths
  * fixed handling of nested SVGs (see [#244](https://github.com/vvvv/SVG/issues/244))
  * fixed crash in use elements with transformation (see [#64](https://github.com/vvvv/SVG/issues/64)) 
  * fixed overflow handling for view boxes (see [#279](https://github.com/vvvv/SVG/issues/279))
  * bounds in path based elements did not consider transformations (see [#281](https://github.com/vvvv/SVG/issues/281))
