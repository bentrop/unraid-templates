# bentrop's Unraid Community Applications Templates

Unified Unraid Community Applications (CA) template repository for open-source Unraid apps and plugins maintained by **bentrop** under the [MIT License](LICENSE).

## Included Applications

| Application | Type | Source Repository | Support |
|---|---|---|---|
| **Gemini Unraid Manager** (`gemini-unraid-manager`) | Docker | [bentrop/gemini-unraid-manager](https://github.com/bentrop/gemini-unraid-manager) | [GitHub Issues](https://github.com/bentrop/gemini-unraid-manager/issues) |
| **Gemini Unraid Manager Guardian** (`gemini-unraid-manager-guardian`) | Docker | [bentrop/gemini-unraid-manager](https://github.com/bentrop/gemini-unraid-manager) | [GitHub Issues](https://github.com/bentrop/gemini-unraid-manager/issues) |
| **VeraCrypt Mount** (`veracrypt.mount`) | Plugin | [bentrop/unraid-veracrypt-mount](https://github.com/bentrop/unraid-veracrypt-mount) | [Unraid Forum](https://forums.unraid.net/topic/201479-plugin-veracrypt-mount-unlock-and-mount-veracrypt-and-truecrypt-volumes-on-unraid/) |

## Automatic Template Sync

Templates in `templates/` and `plugins/` are synced automatically from their upstream source repositories by [`.github/workflows/sync-templates.yml`](.github/workflows/sync-templates.yml) every 6 hours (and on demand via **Actions → Sync templates → Run workflow**).

- Edit templates in their respective source repository (`bentrop/gemini-unraid-manager` or `bentrop/unraid-veracrypt-mount`), not directly here.
- During sync, `<TemplateURL>` in Docker templates is rewritten automatically to point to `https://raw.githubusercontent.com/bentrop/unraid-templates/main/templates/...`, and all XML files are validated before committing.
