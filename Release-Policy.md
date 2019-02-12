# _Draft_

# Release Policy
phpCollab follows the below release strategy in determining the kinds of changes different releases can
accommodate and how lines of development are managed. phpCollab adopters can also expect the following 
for each release type. All new improvements, fixes, enhancements, and changes are weighed against 
the release strategy for consideration in future release.

## Schedules 
The project release schedule is [available here](https://github.com/phpcollab/phpcollab/wiki/Release-Milestones). The 
[maintenance policy](https://github.com/phpcollab/phpcollab/wiki/Maintenance-Policy) is also available.

## SECURITY 
Security releases are a critical minimal change on a release to address a serious confirmed 
security issue. That is, `2.5.0.1` would be `2.5.0` with a minimal change to patch a vulnerability.
All adopters are strongly urged to upgrade to a SECURITY releases as soon as possible. 

## PATCH 
A conservative incremental improvement that includes bug fixes, enhancements and new features 
and is absolutely backward compatible with previous PATCH releases of the same 
MINOR release. (i.e. `2.4.15` is a drop in replacement for `2.4.14`, `2.4.13`, `2.4.12`, etc.). 
Adopters can expect that major APIs, integration points, default behavior, and general 
configuration is mostly the same.

## FEATURE 
An *evolutionary* incremental improvement that includes all PATCH release improvements 
along with fixes and enhancements that could not easily be accommodated without 
breaking backward compatibility or changing default behavior. (i.e. Transitioning from `3.4.x` to `3.5.x`, etc.) 
Adopters can expect general improvements that require moderate changes in APIs, integration points, 
default behavior, and general configuration. Overall the phpCollab code along the MINOR 
development line looks pretty much the same from release to release with clear moderate evolutionary 
changes. FEATURE releases may have a theme or focus that helps coordinate development. 

## MAJOR 
 A *revolutionary* change accommodating sweeping architecture, approach, and
implementation changes. (i.e. Transitioning from `3.5.x` to `4.0.x`, etc.) 
Significant changes in APIs, default behavior, and configuration can be expected. 
Maven overlays may require significant changes and possibly a complete reworking. 
Overall the phpCollab server code line may looked markedly different and integration 
points may require reworking. 
