# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal online resume site (Angular 22, NgModule-based, SCSS, esbuild `@angular/build:application` builder) published to GitHub Pages at https://amirahparman.github.io/. It is a content site: most changes are edits to resume data, not to logic.

## Commands

```
npm start          # ng serve, dev server at http://localhost:4200
npm run build      # production build to dist/amirah-parman.github.io
npm run watch      # development build in watch mode
npm test           # Vitest via @angular/build:unit-test (no *.spec.ts files exist yet, so it reports "No tests found")
npm run deploy     # ng build, then push dist/ to the gh-pages branch via angular-cli-ghpages
```

`npm run deploy` publishes the live site; only run it when asked.

The production build enforces budgets in `angular.json`: 500kb warning / 1mb error for the initial bundle, and **2kb warning / 4kb error per component stylesheet**. A large component `.scss` will fail the build.

## Architecture

- `AppComponent` renders `TabsComponent` (the top nav) plus a `<router-outlet>`. Routes in `app-routing.module.ts`: `/resume` (default), `/job-experience`, `/gallery`. All components are declared in `AppModule` — a new component must be added to its `declarations`, and (like the existing ones) needs `standalone: false` and `changeDetection: ChangeDetectionStrategy.Eager` in its `@Component`, since Angular 22 defaults to standalone + OnPush. Zone-based change detection is kept via `provideZoneChangeDetection()` in `main.ts`. Templates use the built-in `@for`/`@if` control flow.
- `src/app/tabs/main-resume-components/` — `ResumeComponent` composes the resume sections (about-me, personal-info, experiences, educations, skills, certifications, referrals), each its own component.
- `src/app/tabs/job-description.components/` — `JobExperienceDescriptionComponent` is the page shell with a sticky side navigator; `JobDescriptionsComponent` renders the per-company write-ups.
- `src/app/tabs/gallery.components/` — image grid of files in `src/assets/`, referenced by relative paths like `'../../../assets/<file>'` (filenames contain spaces).
- `src/app/models/` — plain classes with constructors (e.g. `Experience`, `JobDescription`). Date strings go in as `'YYYY-MM-DD'`; an empty `toDate` means "current position" (`isCurrent`, and the end date becomes today). `Experience.calculatedYears()` produces the displayed duration text.

### Where the content lives

Resume data is **hardcoded in each component's `ngOnInit`** as `this.datas = [new Model(...), ...]`. The one exception is referrals, which are loaded over HTTP from `src/assets/data/referrals.json` via `ReadJsonFileService`.

Job history appears in three places that must be kept in step when adding or changing a job:
1. `experiences.component.ts` (resume tab) — `companyShortName` field.
2. `job-descriptions.component.ts` (job descriptions tab) — first constructor argument is the same short code, used as the element `id` for anchor scrolling.
3. The sticky navigator links in `job-experience-description.component.html` use `fragment="<short code>"` (router `anchorScrolling` is enabled), so the fragment must match the id from step 2.
