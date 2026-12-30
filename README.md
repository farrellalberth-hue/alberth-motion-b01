# ALBERTH MOTION
Browser-based keyframe workbench for frontend developers. Edit a single object, add/delete keyframes, preview using timeline playback/scrubbing, modify geometry and easing, change duration and shape, choose presets, locally persist a project and export CSS, scroll-driven CSS or GSAP snippets. GSAP export requires GSAP 3 in a target project; scroll CSS requires compatible browser. No remote backend or collaboration. Original lime-on-graphite editor.
## References
Rive, Jitter and Theatre.js public websites reviewed in browser; broad creative-tool principles, not copied UI.
## Case study
Problem: frontend designers need a fast way to translate visual motion into reusable code. Approach: timeline + property inspector + live interpolation with code generation. User can experiment without installing an editor. Run by serving index.html on a static server.

## Live
https://alberth-motion-b01-farrellalberth-hues-projects.vercel.app

QA: verified preset, keyframe property editing, add/delete, generated CSS/GSAP, reload persistence and responsive layout. Browser logged one media AbortError (origin unclear); exported code has not been tested in an external project.
