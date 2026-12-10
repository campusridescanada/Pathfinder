# Pathfinder

Pathfinder is Desmond Anuku's personal site for AI and finance work, built in public. Each build is live, linked and written up, and later builds grow out of earlier ones.

## Builds

| Build | Track | Status |
| --- | --- | --- |
| Campus Rides: a ride-sharing app for students and groups commuting to the same place | AI products | Live |
| Robotics & Automation: Deployments over Demos, a sector initiation on 16 North American companies | Finance | Live |

## How the site works

The whole site is one static page, `index.html`, with no build step.

- **To add a build:** add one object to the `BUILDS` list at the top of the script in `index.html`. The map, cards and build pages update from it.
- **Build log:** add an entry to `LOG`.
- **Contact links:** fill in `CONTACT`.
- **Screenshot:** put a transparent screenshot of the build next to `index.html` and name it in the build's `shot` field.
- **Blog posts:** add an object to `POSTS` (ids start with `post-`; set `guest: true` for guest writers).
- **Forms:** the mailing list (`subscribe`), guest posts (`guest-post`) and contact (`contact`, off until `SETTINGS.contactForm` is true) use Netlify Forms. Submissions appear under Forms in the Netlify project.
- **Editing text in the browser:** open the page with `#edit` at the end of the address, edit any outlined text, then press Copy changes.

## Principle

AI is a pathfinder. We must keep the human in the loop.

Research on this site is independent and for education, not investment advice.
