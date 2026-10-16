> **Important**: Apply these changes **only** when `v1.x.1` is released.
> - `v1.x.0` corresponds to the Harvester release (intended for community users).
> - `v1.x.1` corresponds to the SUSE Virtualization release (intended for SUSE customers).

## Documentation Content

1. In `./versions`, duplicate the directory of the doc version marked `(Dev)` and rename it from v1.x to **v1.(x+1)**.

    *Example*: If the current "Dev" version is v1.9, duplicate its directory and rename the copy to v1.10.

2. In the copied directory (source), perform the following actions:

    1. Go to `modules/en/attachments/`. Rename the Swagger file from `dev-swagger.json` to `v1.x-swagger.json`. Replace `x` with the target minor version number.

        *Example*: If you duplicated v1.9, rename the Swagger file to `v1.9-swagger.json`.

    2. Go to `modules/en/pages/`. Open `api.adoc`, locate the `redoc.standalone.js` script, and update the Swagger file name from `dev-swagger.json` to `v1.x-swagger.json`. Replace `x` with the target minor version number.

        *Example*:

        ```bash
        <script>
            Redoc.init('./_attachments/v1.9-swagger.json',
            {scrollYOffset: '.toolbar'},
            document.getElementById('redoc-container'))
        </script>
        ```

        > **Note**: Copying the existing "Dev" Swagger file is sufficient if the API reference has not changed recently. However, if API changes were made during this release cycle, copy the latest `dev-swagger.json` file directly from the Harvester repository to ensure all updates are included.

## Configuration

Update the following Antora configuration files:

- Antora component descriptors (`antora.yml`): Update the version fields in the `antora.yml` file for each relevant version directory (`./versions/v1.x/antora.yml`).

    *Example*: When v1.9.1 is released, v1.10 becomes the new `(Dev)` version. Update the version metadata across releases as follows:

    | Document Version | File Location | Original Field | Updated Field(s) |
    | :--- | :--- | :--- | :--- |
    | v1.8 | `./versions/1.8/antora.yml` | `display_version: v1.8 (Latest)` | `display_version: v1.8` |
    | v1.9 | `./versions/1.9/antora.yml` | `prerelease: (Dev)` | `display_version: v1.9 (Latest)` |
    | v1.10 | `./versions/1.10/antora.yml` | `version: v1.9` | `version: v1.10` and `prerelease: (Dev)` |

    > **Note:** The original field in v1.10 is `version: v1.9` because the v1.9 directory was duplicated to create the v1.10 directory.

- Playbook files (`playbook-local.yml` and `playbook-remote.yml`): Update the value of `start_page` to target the newly released version.

    *Example*: If v1.9 was just released, update start_page to point to v1.9.

    ```yaml
    site:
      title: SUSE® Virtualization 
      url: /
      start_page: v1.8@virtualization:en:introduction/overview.adoc
    ```