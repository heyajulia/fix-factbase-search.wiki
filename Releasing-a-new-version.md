Releasing a new version is a manual process (and something only Julia can do—at
least for now).

1. Bump the version number in `package.json` and `manifest.json`.
2. Run `source .env`.

   `.env` should set two environment variables: `WEB_EXT_API_KEY` and `WEB_EXT_API_SECRET`.
3. Run `npx web-ext sign --api-key $WEB_EXT_API_KEY --api-secret $WEB_EXT_API_SECRET` from the `src` directory.
4. Run `shasum -a 256 web-ext-artifacts/fix_factbase_search-<version>-an+fx.xpi` to calculate the
   SHA-256 hash.
5. Add a new entry to `updates.json` that looks like:

   ```json
   {
     "version": "<version>",
     "update_link": "https://github.com/heyajulia/fix-factbase-search/releases/download/v<version>/fix_factbase_search-<version>-an+fx.xpi",
     "update_hash": "sha256:0000000000000000000000000000000000000000000000000000000000000000"
   }
   ```

6. Run `git push`.
7. Create a new release using the GitHub UI.

