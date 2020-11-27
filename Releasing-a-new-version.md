Releasing a new version is a manual process (and something only Julia can do—
at least for now).

1. Make awesome changes!
2. Bump the version number in `package.json` and `manifest.json`.
3. Run `source .env`.
4. Run `npm run sign`.
5. Run `shasum -a 256 fix_factbase_search-<version>-an+fx.xpi` to calculate the SHA-256 hash.
6. Add a new entry to `updates.json`, something like:

   ```json
   {
     "version": "<version>",
     "update_link": "https://github.com/heyajulia/fix-factbase-search/releases/download/v<version>/fix_factbase_search-<version>-an+fx.xpi",
     "update_hash": "sha256:0000000000000000000000000000000000000000000000000000000000000000"
   }
   ```

7. Run `git push`.
8. Create a new release using the GitHub UI.
