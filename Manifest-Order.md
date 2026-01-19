Scoop doesn't care how the keys are ordered in a manifest. As a result, I have created a loose convention that dictates how they should be ordered for organization and readability:

1. **Metadata**
    * `##` (comments)
    * `version`
    * `description`
    * `homepage`
    * `license`
        * `identifier`
        * `url`
    * `notes`
2. **Dependencies/Suggestions**
    * `depends`
    * `suggest`
3. **Download/Extraction**
    * `architecture`
        * `32bit`
        * `64bit`
        * `arm64`
    * `url` (or per-architecture under `architecture`)
    * `hash` (or per-architecture under `architecture`)
    * `extract_dir`
    * `extract_to`
    * `cookie` (undocumented)
3. **Installation/Uninstallation**
    * `innosetup`
    * `pre_install`
    * `installer`
        * `file`
        * `script`
        * `args`
        * `keep`
    * `post_install`
    * `pre_uninstall`
    * `uninstaller`
        * `file`
        * `script`
        * `args`
    * `post_uninstall`
4. **Integration**
    * `bin`
    * `shortcuts`
    * `psmodule`
        * `name`
5. **Environment/State**
    * `env_add_path`
    * `env_set`
    * `persist`
6. **Updating**
    * `checkver`
    * `autoupdate`