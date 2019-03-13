# Paragon Roadmap

The current status and upcoming milestones for Paragon.

## Phase 1: Project Tune Up

Dust off this project by upgrading dependencies and trimming stale contributions.

* **ETA:** 3/25/2019
* **Project Kanban:** [https://github.com/edx/paragon/projects/3](https://github.com/edx/paragon/projects/3)

## Phase 2: Minor Updates

All non-breaking improvements. Current thoughts:

* Add per-component npm package exports
  * Support today's import @edx/paragon and also @edx/paragon-{componentName}
  * Look at "Bit"
* Streamline exported package (today including a component from Paragon may add about 500kb to build)
  * Tree shaking
* Swap icons to use FontAwesome React inline SVG: https://github.com/edx/paragon/issues/347
* Storybook should style with edx-bootstrap v2 theme
* Add more components with Reactstrap (non-breaking additions)
  * Add passthrough components
  * be judicious about what components we add to augment the library.
* Docs: combine with edx bootstrap, do work to sort out best way to do this.
* Component Interface Cleanup (maintain backwards compatibility)
  * Paragon components should have similar consistent props
  * write down decisions on naming.
* Stop auto-generating ids on things where it doesn't make sense (i.e. <Icon />)
* Support i18n
* Analytics
* Remove hardcoded English labels
  * Stop using content in a component for aria-labels. They should be required when it makes sense, but not made for you.

## Phase 3: Major Updates & Beyond

All breaking improvements and package redesign. Current thoughts:

* Remove build targets themeable and static. Lose support for use in legacy applications.
* Simplify the ways styles are added in Paragon
* Prefer class strings over imported style objects
* Remove includes of scss in .jsx files
* Remove backwards compatibility for legacy props
* remove asInput()
* Open Issues (with proposed breaking changes)
* Button ‘buttonType’ prop: https://github.com/edx/paragon/issues/358
* Accessibility: hyperlink with icon as content needs required icon label #325
* Leverage Reactstrap (breaking change implementations)
* Where appropriate swap Paragon implementations with Reactstrap passthroughs/wrappers.

