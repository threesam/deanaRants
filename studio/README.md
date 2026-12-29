# deanaRants-studio

## Editor releases

Both Netlify projects point to the same branch. Build this folder separately
while the public reader cannot retrieve its dataset. Use the existing npm 6
lock with Node 14 in an isolated build environment. Run `npm ci --ignore-scripts`
and `npm run build`. Check the generated scripts before publishing. Ship
`dist` with the editor route fallback to the Studio project only.
Verify the app at the root and on a direct visit to `/desk`. The existing
Sanity project returns 404 before sign-in. Restore it before editing.

Publish documents in Sanity. Keep deployment credentials in Netlify.
Rotate the two previously embedded hooks at their respective projects.
