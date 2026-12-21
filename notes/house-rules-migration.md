# House-rules migration

Input for `/story-teller`. Delete this file once the Brief and its issues exist.

Date: 2026-12-21. The rules come from `.claude/skills/angular-developer/`. Each item is code
that breaks a house rule today. The rule stays in the skill as the target for new code.

1. No two-layer facade: `shared/data.service.ts` is the only service (`@Injectable`,
   `private` methods). Components hold RxJS (`logos-list.component.ts`,
   `metacheck.component.ts`).
2. Folders by type and a flat layout: `src/app/shared/` mixes the service and the models.
   Target: `features/logo/`.
3. Interfaces instead of types, and no `.model.ts` / `.fake.ts`: `shared/logo-entry.ts`,
   `shared/logo-metadata.ts`.
4. `changeDetection: OnPush` is set, and `search.component.ts` uses `ngOnChanges`.
5. `styleUrls` (plural) in all 5 components.
6. Reactive forms: `FormControl` / `ReactiveFormsModule` in `search.component.ts`.
   Target: signal forms.
7. Router: no `withComponentInputBinding()`, `ActivatedRoute` is injected in
   `logos-list.component.ts`, and `LogosComponent` is loaded eagerly.
8. Styles: raw colors and px (`search.component.scss` `#c3002f`,
   `logos-list.component.scss` `20px`), and a 650px media query off the breakpoint scale
   (`logos.component.scss`).
9. A bare `::ng-deep` without a comment in `search.component.scss`. It targets pre-MDC
   classes (`.mat-form-field-underline`) that no longer exist, so it is dead CSS.
10. Accessibility (real defects): SVG icons without `aria-hidden`, and icon links with only
    a `title` (`logos-list.component.html`, `search.component.html`). `metacheck` has no
    `<h1>`, and there is no focus-to-h1.
11. `_` prefix: `@let _logosWithoutMetadata` in `metacheck.component.html`. The ESLint rule
    `no-unused-vars` ignores `^_`.
12. `provideBrowserGlobalErrorListeners()` is missing in `app.config.ts`.
13. Specs: `TestBed.createComponent`, `fixture.detectChanges`, and `@Input`/`@Output` in a
    mock (`logos-list.component.spec.ts`). Target: `fixture.whenStable()` and `setInput()`.
14. The production bundle is over budget: 569 kB against a 500 kB budget.
