This guide is for anyone editing a chapter, refreshing a slide, or trying to understand how the offline dashboard fits together. To take the course, start with [Using the course](https://github.com/HoltropAF/Decoding_AI_course/wiki/Using-the-course).

## How the dashboard is built

![System map of the offline dashboard build and optional course workflows](https://raw.githubusercontent.com/HoltropAF/Decoding_AI_course/development/docs/img/system_map.svg)

The Python build packs the Markdown chapters, slides and SVG figures into `course/dashboard.html`. It bundles the page template, Markdown renderer and course version so participants can open one file offline. The browser keeps progress and notes locally. The optional tools in the [Setup guide](https://github.com/HoltropAF/Decoding_AI_course/wiki/Setup-guide) are used in their own exercises.

## Make a change locally

1. Work on `development` and edit the source Markdown or figure for the module.
2. From the repository root, run `python course/build_dashboard.py`.
3. Open `course/dashboard.html` and try the page or exercise you changed.

If you edit a self-check, keep existing **Done when** items in order. The dashboard uses their positions to remember which boxes readers ticked. The [course resources guide](https://github.com/HoltropAF/Decoding_AI_course/blob/development/course/README.md#updating-the-dashboard-for-maintainers) explains how the build reads the course files.

See [Contributing](https://github.com/HoltropAF/Decoding_AI_course/blob/development/CONTRIBUTING.md) for commit and release conventions.
