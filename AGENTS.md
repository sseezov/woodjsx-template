# Building this WoodJSX app

Read README.md, package.json, src/index.js and src/App.jsx first. Check
the installed version with npm ls woodjsx and its exports in
node_modules/woodjsx/src/index.js.
Use the installed API when newer examples differ. Keep dependency
upgrades separate from ordinary feature work.

## Application code

- Start the app once from src/index.js. Keep the existing Vite classic
  JSX transform. It injects h and Fragment for JSX files.
- Keep the layout in src/App.jsx and reusable components in
  src/components/. Follow the counter example for local state.
- Return JSX directly. Use HTML names such as class and for. Write
  condition ? <Panel /> : [] for optional children. Boolean and nullish
  children become visible text.
- JSX creates real nodes. Use a fresh instance for each location.
  Store state in closures, pass values and actions through props, and
  update the smallest affected block explicitly. Preserve input focus.
- Pass a selector and ready content to render(). Resolve requests first.
  Check that the original container is still connected after await.
  Ignore superseded responses when filters or routes change.
- With delegated clicks, use event.target.closest('button') for nested
  icons. Use native listeners for events the installed version lacks.
- Check lifecycle and router exports before importing them. On versions
  with onMount and onUnmount, register cleanup before asynchronous work
  and replace managed subtrees through render().
- Import the framework from woodjsx. Keep framework changes in its own
  repository and generated files in dist.

## Verification

Use npm install for setup and npm run build to check changes. Run
npm run dev for local development or npm run preview after a build.
When checking interactions, exercise repeated updates, navigation away
during loading and recovery from errors where applicable.
